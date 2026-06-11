# Research: sources/bpf-next/drivers/fsi/fsi-master-aspeed.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-master-aspeed.c`
- Purpose: AST2600 hardware FSI master using an OPB bridge to a native FSI engine.
- Important symbols: `fsi_master_aspeed` wraps a generic `fsi_master` plus MMIO base/clock/GPIO; low-level OPB helpers `__opb_read/__opb_write`; exported master callbacks map FSI addresses onto `fsi_base + link * FSI_HUB_LINK_SIZE + id << 21`; `aspeed_master_init()` programs engine reset/mode/delay registers.
- Dependencies/integration: platform driver, clock, optional CFAM reset GPIO and board-specific mux fixup, FSI core registration, and tracepoints for OPB transactions/errors.
- Risks: single `mutex` serializes all HW access; timeouts and `STATUS_ERR_ACK` trigger master reset-style recovery but not deeper per-command retry logic. The probe adds an extra `get_device()` reference after `fsi_master_register()`, yet remove does not obviously `put_device()`, so lifetime management warrants close reading.
- Study notes: compared with GPIO/ColdFire masters, this is a true hardware bridge driver. `tacoma_cabled_fsi_fixup()` is a good example of board-specific policy embedded in the transport.
