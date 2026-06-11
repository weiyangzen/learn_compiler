# Research: sources/binutils-gdb/gdbserver/linux-aarch32-tdesc.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-aarch32-tdesc.cc`
- Builds and caches the single Linux AArch32 target description used here.
- `aarch32_linux_read_description()` lazily calls `aarch32_create_target_description(false)`, sets expedited registers `{ "r11", "sp", "pc" }`, and tags the description with `GDB_OSABI_LINUX`; `is_aarch32_linux_description()` compares pointer identity.
- Depends on target-description builders from `tdesc.h` and `arch/aarch32.h`.
- Integration role: supplies the `target_desc` assigned by AArch32 or compat-mode setup code.
- Risks/study notes: description identity is singleton-pointer based, so `is_aarch32_linux_description` only recognizes this exact cached instance.
