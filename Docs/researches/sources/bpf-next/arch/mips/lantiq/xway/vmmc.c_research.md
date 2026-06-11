# Research: sources/bpf-next/arch/mips/lantiq/xway/vmmc.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/vmmc.c`
Purpose: reserve a coherent 1 MiB CP1 memory area and optionally drive relay GPIOs for VMMC.

Important symbols/configuration: global `cp1_base`; exported `ltq_get_cp1_base()` panics if probe has not run; `vmmc_probe()` allocates coherent memory, stores `CPHYSADDR()` as the base, then requests all GPIOs on the device as output-high and labels them `"vmmc-relay"`.

Dependencies/integration: built as a builtin platform driver on `compatible = "lantiq,vmmc-xway"`.

Risks: no check for failed `dma_alloc_coherent()` before `CPHYSADDR`; global singleton design; coherent virtual address is converted to physical-looking pointer, so callers must know this ABI.

Study notes: this is clearly platform-specific service code for telephony/voice firmware memory.
