# Research: sources/bpf-next/arch/mips/lantiq/xway/dcdc.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/dcdc.c`
Purpose: lightweight platform driver exposing XRX200 DCDC core-voltage information.

Important symbols/configuration: `dcdc_probe()` maps the resource and logs `DCDC_BIAS_VREG1 * 8` mV; matched by `compatible = "lantiq,dcdc-xrx200"`; registered at `arch_initcall`.

Dependencies/integration: standard OF platform driver using Lantiq MMIO helpers only for register access macros.

Risks: global `dcdc_membase` implies single-instance assumption; read-only informational driver.

Study notes: there is no regulator framework integration here.
