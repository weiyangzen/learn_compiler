# Research: sources/bpf-next/drivers/clk/stm32/clk-stm32mp21.c

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp21.c`
- Purpose: STM32MP21 RCC driver on top of the generic core, with stronger security/firewall integration and mostly gate-only clocks tied to indexed parent clocks.
- Important symbols/configuration:
  - Parent indices enum models upstream clocks/interconnect clocks (`HSE`, `FLEXGEN_*`, `ICN_*`, `TIMG*`).
  - `stm32mp21_muxes[]` and `stm32mp21_gates[]` define only mux/gate metadata; no divider table is present in `clk_stm32_clock_data`.
  - Numerous `clk_stm32_gate` objects model bus and kernel clocks separately, often sharing the same gate ID but different parent indices.
  - Composites are only used where a real mux is exposed (`ADC`, `USB2PHY`, `DTS`, `MCO`).
  - Security machinery:
    - `stm32_rcc_get_access()` checks RCC security/CID/semaphore registers.
    - `stm32mp21_check_security()` either grants firewall access via `stm32_firewall_grant_access_by_id()` for `SEC_RIFSC` IDs or checks RCC access bits directly.
  - `stm32mp21_reset_cfg[]` maps reset IDs to RCC registers/bits, including special set/clear-style watchdog kernel resets.
- Dependencies: generic clock/reset framework, `stm32_firewall_device`, DT binding headers for clocks/resets, SoC RCC register header.
- Integration role: `stm32mp21_data` wires clock tables, reset tables, gate count storage, and security callback into the shared `stm32_rcc_init()` path.
- Risks:
  - Many logical clocks share a single gate ID; correctness depends on `gate_cpt[]` reference counting in the core layer.
  - Access control is nuanced: secure bit, CID filter mode, semaphore mode, and optional firewall all affect visibility. Misinterpreting `sec_id` values would drop clocks entirely.
  - MCO security IDs (`MP21_RIF_RCC_MCO1/2`) are direct integers, unlike `SEC_RIFSC()`-encoded values; reviewers need to distinguish those cases.
- Study notes: MP21 shows how the generic core scales to a clock tree driven mostly by indexed parent clocks rather than named parent strings, and how security policy can become as important as topology.
