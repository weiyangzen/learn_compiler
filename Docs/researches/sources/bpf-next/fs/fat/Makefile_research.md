# Research: sources/bpf-next/fs/fat/Makefile

Source group: `group-003582-35c72a477bd7`
Grouped report: `Docs/researches/groups/group-003582-35c72a477bd7_research.md`

## `sources/bpf-next/fs/fat/Makefile`
Purpose: build rules for FAT-family filesystem objects.

Important symbols/configuration:
- `obj-$(CONFIG_FAT_FS) += fat.o`
- `obj-$(CONFIG_VFAT_FS) += vfat.o`
- `obj-$(CONFIG_MSDOS_FS) += msdos.o`
- `fat-y := cache.o dir.o fatent.o file.o inode.o misc.o nfs.o`
- Frontend-specific objects: `vfat-y := namei_vfat.o`, `msdos-y := namei_msdos.o`
- Test target: `obj-$(CONFIG_FAT_KUNIT_TEST) += fat_test.o`

Dependencies/integration role:
- Encodes the split between the shared FAT core (`fat.o`) and the two naming/semantics frontends (`vfat.o`, `msdos.o`).
- Mirrors the Kconfig structure exactly: enabling a frontend links the common FAT core plus its own namei implementation.

Risks:
- Build composition is simple, but it implies interface boundaries: shared logic is in `fat-y`, while filename semantics differ in the frontend-specific objects.
- `fat_test.o` is independently gated, so tests can build alongside normal objects without altering production link composition.

Study notes:
- This is a concise map of the FAT codebase shape: common cache/dir/FAT-entry/inode/NFS logic in the core, frontend differences isolated to `namei_*`.
