# Research: sources/bpf-next/drivers/remoteproc/meson_mx_ao_arc.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/meson_mx_ao_arc.c`
- Purpose: Amlogic Meson AO ARC remoteproc driver that boots an always-on ARC core from a chunk of SRAM obtained from a genalloc pool, with custom remap/security register programming.
- Important symbols/config: `struct meson_mx_ao_arc_rproc_priv` stores remap/cpu MMIO bases, SRAM allocation info, reset/clock, and SECBUS2 regmap; boot flow programs `AO_REMAP_REG*`, `AO_SECURE_REG0`, resets ARC, then writes translated SRAM base into `AO_CPU_CNTL`; `MESON_AO_RPROC_SRAM_USABLE_BITS` constrains legal physical address bits.
- Dependencies/integration: uses `firmware-name` property if present, SRAM pool phandle `"sram"`, syscon phandle `"amlogic,secbus2"`, named MMIO resources `"remap"` and `"cpu"`, one reset, and one clock.
- Risks/study notes: driver allocates the entire available SRAM pool and exposes it as address space starting at remote `0x0`; start sequence contains hardware-behavior comments based on trial-and-error; uses plain `rproc_add()`/`rproc_del()` rather than devm helpers, so remove path matters.
