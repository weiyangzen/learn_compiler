# Research: sources/binutils-gdb/gdb/syscalls/mips-n64-linux.xml.in

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/mips-n64-linux.xml.in`
Template/input for MIPS n64 numbering. It is the same visible syscall inventory as the generated `.xml`, but without semantic `groups`, so it likely exists to preserve a close reflection of the kernel table while later tooling decorates it. Dependency and schema pattern match the other `.in` files: kernel source comment plus `gdb-syscalls.dtd`, with `<!DOCTYPE feature ...>`. Integration role is straightforward raw ABI data. Study note: compare this file to `linux-defaults.xml.in` when checking why any generated n64 entry is ungrouped; the split makes group coverage bugs easier to localize.
