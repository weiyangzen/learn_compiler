# Research: sources/bpf-next/drivers/media/pci/smipcie/Makefile

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/smipcie/Makefile`
- Purpose: build recipe for the SMI PCIe driver.
- Important symbols/configuration:
  - Aggregates `smipcie-main.o` and `smipcie-ir.o` into `smipcie.o`.
  - Tied to `CONFIG_DVB_SMIPCIE`.
  - Adds include paths for tuner and frontend headers under `drivers/media`.
- Integration role:
  - Confirms the functional split: core device/DVB logic in `main`, IR logic in `ir`.
- Study notes:
  - The explicit `ccflags-y` explains why frontend-specific headers are directly included from driver code.
