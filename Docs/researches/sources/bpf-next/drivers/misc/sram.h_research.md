# Research: sources/bpf-next/drivers/misc/sram.h

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/sram.h`
- Purpose: local shared definitions for the SRAM driver family.
- Important symbols: `struct sram_config`, `struct sram_partition`, `struct sram_dev`, `struct sram_reserve`; conditional `CONFIG_SRAM_EXEC` declarations/stubs.
- Dependencies: relies on kernel types like `gen_pool`, `bin_attribute`, `resource`, `mutex`, but intentionally keeps only driver-local structure layout and hook prototypes.
- Integration role: ties `sram.c` and `sram-exec.c` together; `sram_partition.list` is reused by the exec-helper global list.
- Risks: under `!CONFIG_SRAM_EXEC`, `protect-exec` requests fail with `-ENODEV`, so DT authors must ensure kernel config matches their SRAM layout expectations.
- Study notes: `sram_partition` only stores `base`, `pool`, `battr`, `lock`, and `list`; higher-level semantics all live in the C files.
