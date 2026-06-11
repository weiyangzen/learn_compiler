# Research: sources/bpf-next/drivers/base/firmware_loader/builtin/Makefile

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/builtin/Makefile`
- Purpose: generates assembly/object blobs for `CONFIG_EXTRA_FIRMWARE` files and emits entries into the `.builtin_fw` linker section.
- Important symbols: `fwdir` path normalization, generated targets `$(CONFIG_EXTRA_FIRMWARE:.gen.o)`, and `filechk_fwbin` template emitting `_fw_*_name`, `_fw_*_bin`, `_fw_end`.
- Dependencies: Kbuild variables like `$(srctree)`, `CONFIG_64BIT`, `CONFIG_ARM`, and firmware files present under `CONFIG_EXTRA_FIRMWARE_DIR`.
- Integration role: build-time producer for the linker-defined `__start_builtin_fw` / `__end_builtin_fw` table consumed by `builtin/main.c`.
- Risks / study notes: firmware filenames are sanitized into symbol fragments with separator replacement; `.o` files depend on the binary payloads directly, not only generated `.S`, so firmware file changes rebuild correctly.
