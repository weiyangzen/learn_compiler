# Research: sources/bpf-next/drivers/media/tuners/fc0013-priv.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/fc0013-priv.h`
- Purpose: private FC0013 state plus legacy logging macros.
- Important symbols: `struct fc0013_priv` with adapter/address, `dual_master`, `xtal_freq`, and last frequency/bandwidth; custom `err/info/warn` macros wrap `printk`.
- Dependencies: none beyond kernel logging and common xtal enum usage in the `.c`.
- Integration role: state holder for the FC0013 driver.
- Risks: local macro names `err/info/warn` are very generic and can collide stylistically with broader kernel conventions.
- Study notes: unlike FC0012, this private header also defines the driver’s logging style.
