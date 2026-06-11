# Research: sources/bcc/src/lua/bpf/elf.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/elf.lua`
Purpose: minimal libelf-based ELF reader for resolving load addresses and symbol offsets, mainly for uprobe symbol translation.

Important symbols/configuration: FFI declares libelf/GElf types and APIs; `M.open(path)` returns a `struct Elf_object` with methods `close()`, `loadaddr()`, and `resolve(name, pattern)`. Optional C++ demangling is controlled by `CPP_DEMANGLER` or auto-discovery of `c++filt` on `PATH`.

Dependencies/integration: depends on `syscall`, `ffi`, and system `libelf`. Used by `bpf.lua`’s `uprobe()` to turn `object:symbol` into file+offset.

Risks: symbol resolution walks both `SYMTAB` and `DYNSYM` linearly, so large objects may be slow. Demangling shells out via `io.popen`, which is operationally convenient but external-process-dependent.

Study notes: `resolve(k, pattern)` can exact-match or `string.match` depending on `pattern`. `loadaddr()` returns the first `PT_LOAD` segment virtual address, which is then subtracted from symbol value for uprobe offsets.
