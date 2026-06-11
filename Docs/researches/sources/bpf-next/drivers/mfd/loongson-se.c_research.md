# Research: sources/bpf-next/drivers/mfd/loongson-se.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/loongson-se.c`
Purpose: controller/MFD driver for the Loongson Security Engine, managing controller commands, per-engine command buffers in coherent DMA memory, interrupt completion, and child enumeration for RNG/TPM engines.  
Important symbols/configuration: `struct loongson_se`, controller command format `loongson_se_controller_cmd`, exported APIs `loongson_se_send_engine_cmd()` and `loongson_se_init_engine()`, DMA partitioning strategy, and child cells `"loongson-rng"` / `"tpm_loongson"`.  
Dependencies/integration: ACPI-matched platform device `LOON0011`, MMIO, coherent DMA, multiple IRQs, and external users of the exported engine API defined in `<linux/mfd/loongson-se.h>`.  
Risks/study notes: DMA memory layout is implicit and reused creatively (`engine0` buffer backing command buffers); interrupt/completion behavior and engine initialization ordering are the key areas to study.
