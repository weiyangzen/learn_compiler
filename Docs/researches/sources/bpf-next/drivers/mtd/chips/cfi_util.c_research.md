# Research: sources/bpf-next/drivers/mtd/chips/cfi_util.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/cfi_util.c`
- Purpose: shared CFI utility layer for command encoding, query-mode entry/exit, primary-table reads, delay handling, and region-wise callbacks independent of a specific command set.
- Important symbols: `cfi_udelay()`, `cfi_build_cmd_addr()`, `cfi_build_cmd()`, `cfi_merge_status()`, `cfi_send_gen_cmd()`, `cfi_qry_mode_on/off()`, `cfi_read_pri()`, `cfi_fixup()`, and `cfi_varsize_frob()`.
- Dependencies: central `map_info`/`cfi_private` geometry fields (`bankwidth`, `interleave`, `device_type`), endian helpers (`cpu_to_cfi16/32`, `cfi16_to_cpu`, `cfi32_to_cpu`), and generic MTD erase-region metadata.
- Integration role: these helpers are used by both probe-time code and command-set implementations; `cfi_varsize_frob()` is the shared “iterate aligned variable-size regions” primitive used by lock/frob helpers such as `fwh_lock.h`.
- Risks and study notes: much of the correctness depends on bus-width/interleave math, so `chip_mode` and `chips_per_word` are the key study points; `cfi_qry_mode_on()` tries multiple vendor-specific sequences, which is compatibility logic rather than strict spec logic; `cfi_qry_mode_off()` contains a hardcoded ST M29W128G reset quirk.
