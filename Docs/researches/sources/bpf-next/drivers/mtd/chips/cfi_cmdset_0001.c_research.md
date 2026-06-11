# Research: sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0001.c

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0001.c`
Purpose: Intel/Sharp CFI command-set NOR flash driver (`0x0001`), also exported as aliases `0003` and `0200`. It builds `mtd_info`, probes/normalizes vendor PRI data, manages erase regions, and implements read/write/erase/lock/OTP/XIP/suspend/resume/reset flows.

Important symbols/configuration: `cfi_cmdset_0001()` is the constructor, installing default MTD ops and loading PRI data with `read_pri_intelext()`. Fixup tables (`cfi_fixup_table`, `jedec_fixup_table`, `fixup_table`) encode vendor/device quirks: Atmel PRI conversion, Sharp partition config reset, ST timeout/geometry fixes, power-up lock handling, buffer-write enablement. `cfi_intelext_setup()` expands erase-region metadata and allocates per-region `lockmap`. `cfi_intelext_partition_fixup()` rewrites `cfi_private` into virtual chips when hardware partitions are exposed. Core state arbitration is in `chip_ready()`, `get_chip()`, `put_chip()`. Data-path ops are `cfi_intelext_read`, `cfi_intelext_write_words`, `cfi_intelext_writev`/`write_buffers`, `cfi_intelext_erase_varsize`, lock/unlock helpers, and OTP walkers under `CONFIG_MTD_OTP`. XIP-specific wait logic is substantial and compiled under `CONFIG_MTD_XIP`.

Dependencies: CFI/map/MTD infrastructure, chip state machine enums in `struct flchip`, reboot notifier, optional OTP/XIP support, helper header `fwh_lock.h`.

Integration role: one of the primary NOR backends selected by `CONFIG_MTD_CFI_INTELEXT`; it attaches to a probed `map_info`, owns command sequencing, and guarantees flash reset on reboot/unload.

Risks: complex concurrency across partitions and shared physical chips; many operations depend on exact chip state transitions and suspend/resume semantics; PRI parsing uses variable-length structures with iterative reallocation; fixups deliberately rewrite hardware-reported capabilities, so bad identification can misconfigure write/lock behavior; OTP and power-up-lock restore paths are destructive if wrong.

Study notes: study in layers: constructor/fixups, `cfi_intelext_setup()`, chip arbitration (`get_chip`/`put_chip`), then one operation path such as buffer write or erase. The virtual-partition rewrite in `cfi_intelext_partition_fixup()` is a key architectural detail because it changes how later code sees chip topology.
