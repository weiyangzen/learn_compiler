# Research: sources/bpf-next/include/linux/jz4780-nemc.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/jz4780-nemc.h`
- Purpose: public interface for the JZ4780 external memory controller, especially bank typing and assertion control.
- Important symbols: `JZ4780_NEMC_NUM_BANKS`, `enum jz4780_nemc_bank_type`, `jz4780_nemc_num_banks()`, `jz4780_nemc_set_type()`, `jz4780_nemc_assert()`.
- Dependencies: `<linux/types.h>`, `struct device`.
- Integration role: allows NAND/SRAM-related drivers to configure shared NEMC bank behavior.
- Risks: numbering note says actual banks are 1-based despite `NUM_BANKS` being 7; callers must not assume simple zero-based valid-bank iteration.
- Study notes: the API is intentionally narrow, suggesting policy/state ownership stays in the controller driver.
