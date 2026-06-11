# Research: sources/bpf-next/drivers/ssb/pcmcia.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/ssb/pcmcia.c`
Implements the PCMCIA hostbus backend for SSB: config-space byte I/O helpers, core/segment switching, MMIO read/write ops in `ssb_pcmcia_ops`, SPROM read/write/sysfs plumbing, CIS tuple parsing for invariants, and host init/exit. Important state is cached in `bus->mapped_device` and `bus->mapped_pcmcia_seg`, synchronized with `bar_lock`; dependencies are PCMCIA CIS/config APIs, generic MMIO helpers, and shared SPROM/sysfs helpers. Risks visible here: `ssb_pcmcia_sprom_check_crc()` is a stub that always succeeds, and `ssb_pcmcia_block_read()` / `ssb_pcmcia_block_write()` compute `addr` before `select_core_and_segment()` may rewrite `offset`, so segment-switching/block-I/O deserves close study.
