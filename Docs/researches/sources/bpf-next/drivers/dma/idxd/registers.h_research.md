# Research: sources/bpf-next/drivers/dma/idxd/registers.h

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/idxd/registers.h`
Purpose: master register/bitfield description for the IDXD driver family, including device capability/config/state registers, perfmon registers, and EVL layout.

Important symbols/configuration:
- PCI IDs and device versions: `PCI_DEVICE_ID_INTEL_*`, `DEVICE_VERSION_*`.
- MMIO offsets and unions for core blocks: `gen_cap_reg`, `wq_cap_reg`, `group_cap_reg`, `gencfg_reg`, `genctrl_reg`, `gensts_reg`, `cmdsts_reg`, `sw_err_reg`, `evlcfg_reg`, `evl_status_reg`.
- Command opcodes and errors: `enum idxd_cmd`, `enum idxd_cmdsts_err`.
- WQ/group config layout: `union wqcfg`, `struct grpcfg`, offset macros like `WQCFG_OFFSET`, `GRPWQCFG_OFFSET`.
- Perfmon layout: `union idxd_perfcap`, `union idxd_cntrcfg`, `union event_cfg`, `union filter_cfg`.
- EVL entry definitions: `struct __evl_entry`, `struct dsa_evl_entry`, `struct iax_evl_entry`.

Dependencies:
- Includes UAPI `linux/idxd.h`, so some ABI-visible structures/constants come from there.
- Used across `irq.c`, `perfmon.c`, `sysfs.c`, and likely config/probe code not shown.

Integration role:
- This is the hardware contract layer: almost every IDXD source file uses these offsets and unions to encode/decode MMIO and log records.

Risks:
- Packed bitfield unions are hardware-ABI sensitive; endianness/layout assumptions are implicit.
- Macro-heavy addressing can hide unit mismatches; callers must know which offsets are BAR-relative vs perfmon-table-relative.
- `struct __evl_entry` interpretation varies by error code, so misuse can corrupt fault decoding.

Study notes:
- Treat this file as the map for the rest of the IDXD sources.
- The EVL and perfmon sections are especially relevant to `irq.c` and `perfmon.c`.
