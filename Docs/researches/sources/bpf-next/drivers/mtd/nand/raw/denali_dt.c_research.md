# Research: sources/bpf-next/drivers/mtd/nand/raw/denali_dt.c

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/denali_dt.c`
- Purpose: Device Tree frontend for Denali controllers, mapping compatibles to ECC capabilities and controller quirks, handling clocks/resets/resources, and instantiating child NAND chips from DT `reg` banks.
- Important symbols/config:
  - `struct denali_dt` embeds `struct denali_controller` plus three clocks and two resets.
  - `struct denali_dt_data` carries per-compatible overrides: fixed revision, capability flags, OOB skip bytes, and ECC caps.
  - ECC caps are declared with `NAND_ECC_CAPS_SINGLE(...)` for SoCFPGA and UniPhier variants.
  - Child chip parsing is in `denali_dt_chip_init()`.
- Dependencies/integration:
  - Uses OF match data, named MMIO resources (`denali_reg`, `nand_data`), reset controller API, and core helpers `denali_init()` / `denali_chip_init()`.
  - Probe order matters: enable clocks, deassert `rst_reg` before `rst`, wait for bootstrap, initialize core, then walk child nodes.
- Risks:
  - Reset sequencing is hardware-critical; the comment explicitly says reversing it causes unpredictable behavior.
  - Capability tables are static and per-compatible, so unsupported SoC variants need explicit additions here rather than relying on runtime discovery.
- Study notes: this file is mostly policy injection into the generic core. Start with the `denali_dt_data` tables to understand per-platform ECC/OOB assumptions, then trace `probe()` for resource ownership and reset timing.
