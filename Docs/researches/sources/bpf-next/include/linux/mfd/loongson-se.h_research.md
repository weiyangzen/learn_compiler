# Research: sources/bpf-next/include/linux/mfd/loongson-se.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/loongson-se.h`
Purpose: core definitions for the Loongson security engine, including controller command registers, interrupt bits, engine IDs, per-engine command buffer sizing, and engine runtime structure. Important symbols: controller command IDs (`SE_CMD_SET_DMA`, `SE_CMD_SET_ENGINE_CMDBUF`), interrupt/status register offsets, engine IDs for RNG/TPM, `SE_ENGINE_CMD_SIZE`, `struct loongson_se_engine`, and APIs `loongson_se_init_engine()` / `loongson_se_send_engine_cmd()`. Dependencies/integration: child functionality such as RNG or TPM likely builds on an allocated `loongson_se_engine` tied back to an opaque parent `struct loongson_se`. Risks/study notes: the header references `struct loongson_se` without defining it here and uses plain `uint` fields, so it assumes surrounding kernel typedef availability. DMA buffer ownership and command/response buffer lifetime are central but only implicit in the struct layout.
