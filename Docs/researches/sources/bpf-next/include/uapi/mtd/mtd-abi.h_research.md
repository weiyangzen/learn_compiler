# Research: sources/bpf-next/include/uapi/mtd/mtd-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/mtd/mtd-abi.h`
Core MTD userspace ABI: erase/OOB/read-write request structs, device capability flags, OTP modes, obsolete NAND ECC layouts, and the main `MEM*`, `OTP*`, `ECC*`, and `MTDFILEMODE` ioctls. Important symbols are `mtd_write_req`, `mtd_read_req` with ECC stats, legacy `mtd_oob_buf` vs 64-bit `mtd_oob_buf64`, and `mtd_type_is_nand_user()`; it depends on `<linux/types.h>` and ioctl macros, and references types declared later in the same header. Integration role is the canonical char-device contract for MTD tooling; risks are legacy/modern ioctl coexistence, mixed 32/64-bit layouts, raw userspace address fields encoded as integers, and mode interactions between `MTD_OPS_*` and per-fd `MTD_FILE_MODE_*`.
