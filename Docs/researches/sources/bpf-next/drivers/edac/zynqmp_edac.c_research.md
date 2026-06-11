# Research: sources/bpf-next/drivers/edac/zynqmp_edac.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/edac/zynqmp_edac.c`
- Purpose: EDAC device driver for ZynqMP on-chip memory (OCM) ECC. It reports CE/UE interrupts, exposes debugfs-based fault injection, and registers as a single EDAC device named `zynqmp_ocm`.
- Important symbols: `struct edac_priv` stores MMIO base, accumulated stats, formatted message buffer, and debug-only injection settings; `get_error_info()` reads CE/UE fault address/data registers and clears status; `handle_error()` converts `ecc_status` into `edac_device_handle_ce/ue()` calls; `intr_handler()` is the sole runtime path.
- Integration/deps: platform MMIO resource, one IRQ, EDAC core device API, DT match `xlnx,zynqmp-ocmc-1.0`, and optional debugfs files `inject_fault_count`, `inject_ue_bitpos`, `inject_ce_bitpos`.
- Risks/study notes: `get_error_info()` uses `if ... else if`, so simultaneous CE and UE bits would only process one side per interrupt read. `inject_ue_write()` uses `char buf[6]` and then writes `buf[len] = '\0'`; when `len == 6` this is out-of-bounds, and the tiny buffer also truncates realistic `"<n>,<n>"` input easily. The driver only uses IRQ mode; there is no polling fallback in the visible code.
