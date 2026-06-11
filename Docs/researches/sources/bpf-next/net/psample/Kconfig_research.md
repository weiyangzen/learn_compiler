# Research: sources/bpf-next/net/psample/Kconfig

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psample/Kconfig`
Purpose: build-time toggle for the packet-sampling generic netlink channel.

Important symbols/configuration:
- `menuconfig PSAMPLE` is `tristate`, default `n`, module name `psample`.
- Help text defines it as a userspace-facing sampled-packet metadata channel.

Dependencies:
- None beyond user choice.

Integration role:
- Gates compilation of `psample.c`.

Risks:
- None; configuration-only.

Study notes:
- Confirms the feature is transport/control-plane oriented, not a packet path by itself.
