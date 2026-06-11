# Research: sources/binutils-gdb/gdb/features/microblaze-linux.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/microblaze-linux.c`
Generated full target description initializer for Linux/MicroBlaze. It sets architecture via `bfd_scan_arch("MicroBlaze")`, OS ABI to Linux, then emits the full core feature with fixed register numbers into global `tdesc_microblaze_linux`. Risk is hard coupling between XML include graph and generated numbering; because Linux adds only OS metadata here, register content remains identical to the generic core schema.
