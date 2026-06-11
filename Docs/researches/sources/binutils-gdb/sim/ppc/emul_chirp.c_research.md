# Research: sources/binutils-gdb/sim/ppc/emul_chirp.c

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/emul_chirp.c`
Implements Open Firmware/CHRP client-interface emulation, including service dispatch, device-tree queries, instance/path/property operations, simple memory claim/release, boot/exit control flow, and firmware layout/bootstrap setup. Important pieces are `chirp_read_t2h_args`/`chirp_write_h2t_args`, many `chirp_emul_*` handlers, the `services[]` dispatch table, ELF `.note` parsing for firmware layout hints, and `emul_chirp_create` which builds firmware code/stack/hash-table mappings into the device tree. Dependencies are extensive: device/property/instance APIs, tree parsing, BFD sections, PSIM event queue, register/MSR constants, and generic emulation helpers. Risks/study notes: several services remain stubbed with `error()`, the file assumes specific property/tree conventions, there are many fixed-size buffers and string-formatting hazards, and virtual-mode support is partial despite elaborate setup logic.
