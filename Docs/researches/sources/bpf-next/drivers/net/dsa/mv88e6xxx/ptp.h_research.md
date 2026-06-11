# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/ptp.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/ptp.h`
- **Purpose:** PTP register definitions and feature-gated declarations.
- **Key symbols:** TAI config/status/time offsets, 6165-specific PTP global/per-port registers, `ptp_to_chip()` helper, and exported per-family `mv88e6xxx_ptp_ops`.
- **Dependencies/integration:** Compile-time split on `CONFIG_NET_DSA_MV88E6XXX_PTP`; non-PTP builds get inert inline stubs and empty ops objects.
- **Risks:** Callers must tolerate both real and stubbed implementations depending on Kconfig; register offsets differ notably between 6352-style and 6165-style blocks.
- **Study notes:** Useful as the compact map of which register space `ptp.c` is actually talking to.
