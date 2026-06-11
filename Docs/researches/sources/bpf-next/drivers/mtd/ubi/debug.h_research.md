# Research: sources/bpf-next/drivers/mtd/ubi/debug.h

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

## `sources/bpf-next/drivers/mtd/ubi/debug.h`
Public debug/fault-injection header for the UBI subsystem. It defines assertion/logging helpers, declares debugfs/dump APIs, and centralizes the inline predicates used by the I/O path to decide whether to simulate failures.

Important symbols/config:
- `ubi_assert`, `ubi_dbg_msg`, and category macros `dbg_gen`, `dbg_eba`, `dbg_wl`, `dbg_io`, `dbg_bld`.
- Legacy stochastic injectors: `ubi_dbg_bitflip`, `ubi_dbg_write_failure`, `ubi_dbg_erase_failure`.
- Bitmask-controlled fault classes: `MASK_POWER_CUT_*`, `MASK_BITFLIPS`, `MASK_ECCERR`, `MASK_READ_FAILURE*`, `MASK_WRITE_FAILURE`, `MASK_ERASE_FAILURE`, `MASK_IO_FF_*`, `MASK_BAD_HDR_*`.
- Inline decision helpers: `ubi_dbg_is_power_cut`, `ubi_dbg_is_bitflip`, `ubi_dbg_is_write_failure`, `ubi_dbg_is_erase_failure`, `ubi_dbg_is_read_failure`, `ubi_dbg_is_ff`, `ubi_dbg_is_bad_hdr`, etc.
- Debug-state accessors: `ubi_dbg_is_bgt_disabled`, `ubi_dbg_chk_io`, `ubi_dbg_chk_gen`, `ubi_dbg_chk_fastmap`, `ubi_enable_dbg_chk_fastmap`.

Dependencies/integration:
- Included widely through `ubi.h`; it is the policy layer consumed by low-level I/O, fastmap, and WL code.
- When `CONFIG_MTD_UBI_FAULT_INJECTION` is off, the injected-failure helpers collapse to `false`, preserving low runtime cost.

Risks:
- The subsystem effectively has two fault-injection mechanisms: older random booleans in `ubi->dbg` and the newer mask + fault-attr system; callers may need to understand both.
- `ubi_assert` only logs/stack-dumps; it does not stop execution, so invariant violations may continue into later corruption paths.

Study notes:
- This header explains many “why did the I/O path suddenly return synthetic corruption?” cases.
- The caller bitmasks are ABI-like inside UBI: code elsewhere must pass the right `MASK_*` selector to get targeted failures.
