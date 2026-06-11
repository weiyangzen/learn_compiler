# Research: sources/bpf-next/drivers/memory/stm32-fmc2-ebi.c

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/stm32-fmc2-ebi.c`
Purpose: configurable STM32 FMC2 external bus interface driver for SRAM/PSRAM/NOR chip-selects. It parses child DT nodes, validates requested bus mode/timings, programs per-CS FMC2 registers, instantiates child devices, and preserves state across PM transitions.

Important symbols/configuration:
- `struct stm32_fmc2_ebi` stores controller state plus saved `BCR/BTR/BWTR` setups, shared registers, bank ownership, semaphore/CID state, and whether privileged access to CFGR is allowed.
- `struct stm32_fmc2_prop` describes one DT property end-to-end: name, validation callback, ns-to-cycles conversion, and register application logic.
- Two property tables exist: generic MP1 and MP25-specific, reflecting different placement of common-clock settings and low-pulse configuration.
- `stm32_fmc2_ebi_set_trans_type()` is the main mode encoder; it maps enumerated transaction types to BCR/BTR/BWTR bitfields.

Dependencies/integration:
- Uses regmap-on-syscon/device-node, runtime PM, optional reset, DT child enumeration, and `of_platform_populate()` for downstream devices.
- MP25 adds resource isolation/firewall checks via `FMC2_SECCFGR`, `CIDCFGR`, and semaphores in `SEMCR`.

Risks:
- Property parsing skips invalid-in-context properties by returning success when `check()` fails; that is forgiving but can hide DT mistakes.
- Access control on MP25 is subtle: some configuration is allowed only when `access_granted`, while bank-local programming may still proceed.
- Timing conversion functions return `u32` but use `regmap_read()` error paths; negative errors collapse into large unsigned values if misused.
- Bank assignment includes `FMC2_NAND`; `nwait` sharing rules can reject mixed topologies late in parse.

Study notes:
- This file is essentially a DT-property interpreter plus register policy engine.
- For understanding behavior, follow `probe()` -> `parse_dt()` -> `setup_cs()` -> per-property callbacks.
