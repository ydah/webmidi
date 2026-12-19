<div align="center">

# Webmidi

<p align="center">
  <a href="https://rubygems.org/gems/webmidi"><img src="https://img.shields.io/gem/v/webmidi?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/webmidi"><img src="https://img.shields.io/gem/dt/webmidi?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="webmidi.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2.0"></a>
  <a href="https://github.com/ydah/webmidi/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/webmidi/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/webmidi/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/webmidi/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/webmidi/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/webmidi/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/webmidi/issues"><img src="https://img.shields.io/github/issues/ydah/webmidi?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#requirements">Requirements</a> · <a href="#installation">Installation</a> · <a href="#quick-start">Quick Start</a> · <a href="#development">Development</a> · <a href="#license">License</a>
</p>

</div>

Webmidi is a pure-Ruby MIDI library inspired by the W3C Web MIDI API.
It provides MIDI messages, ports, Standard MIDI File I/O, middleware,
network MIDI, and MIDI 2.0 UMP support with zero runtime dependencies.

## Requirements

- Ruby 3.2 or newer

## Installation

```ruby
gem "webmidi"
```

## Quick Start

```ruby
require "webmidi"

loopback = Webmidi::Virtual::Loopback.create(name: "Demo")

loopback.input.on_message do |message|
  puts message.to_hex
end

loopback.output.note_on(60, velocity: 100)
loopback.output.note_off(60)

loopback.close
```

## Core APIs

```ruby
# MIDI messages
message = Webmidi::Message.note_on(:C4, velocity: 100, channel: 0)
message.to_bytes # => [0x90, 60, 100]

parsed = Webmidi::Message.from_bytes(0x90, 60, 100)

# Standard MIDI Files
sequence = Webmidi::SMF::Sequence.read("input.mid")
sequence.write("output.mid")

# MIDI 2.0 UMP
ump = Webmidi::Message.upgrade(message)
midi1 = Webmidi::Message.downgrade(ump)
```

## Included

- MIDI 1.0 channel and system messages
- MIDI byte parsing, stream parsing, and running status support
- Virtual input/output ports and loopback ports
- Standard MIDI File format 0/1 reader and writer
- Middleware for filtering, transposition, velocity changes, logging, recording, and routing
- Music helpers for notes, chords, scales, rhythm, and frequencies
- RTP-MIDI, AppleMIDI negotiation, and OSC bridging
- MIDI 2.0 Universal MIDI Packet parsing and MIDI 1.0 conversion

## Development

```bash
bundle install
bundle exec rake spec
bundle exec rake release:check
```

## License

MIT License. See [LICENSE.txt](LICENSE.txt).
