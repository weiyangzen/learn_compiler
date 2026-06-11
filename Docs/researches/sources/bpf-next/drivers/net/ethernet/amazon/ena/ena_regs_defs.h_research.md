# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_regs_defs.h

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_regs_defs.h`
- Purpose: ENA MMIO register offsets, reset-reason enum values, and register bitfield masks.
- Important symbols: `enum ena_regs_reset_reason_types` is used widely in reset reporting; register offsets cover admin queues, AENQ, device control/status, RSS update, and PHC doorbell; masks/shifts define how software programs these registers.
- Dependencies: none beyond standard integer/macro context; designed as a low-level spec header.
- Integration role: supplies the numeric contract used by `ena_com` and higher layers when issuing resets, parsing device capabilities, and programming MMIO-admin interactions.
- Risks: this is hardware ABI. Any mismatch against device expectations would break initialization or diagnostics; reset reasons are surfaced across many code paths and need stable meaning.
- Study notes: useful anchor for mapping high-level reset calls in `ena_netdev.c` to concrete device register semantics.
