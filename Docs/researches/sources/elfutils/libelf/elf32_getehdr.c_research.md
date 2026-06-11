# Research: sources/elfutils/libelf/elf32_getehdr.c

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_getehdr.c`
Purpose: fetches the ELF header, lazily fixing the ELF class on first access and providing both public and internal write-lock-held paths.

Important symbols/configuration:
- `getehdr_impl(Elf *elf, int wrlock)` contains shared logic.
- `__elfw2(...,getehdr_wrlock)` is the internal variant for callers already holding a write lock.
- `elfw2(...,getehdr)` acquires/release a read lock around the shared logic.
- If `elf->class == 0`, the code upgrades from read lock to write lock before setting class.

Dependencies:
- `libelf.h`, `stddef.h`, `libelfP.h`.
- Uses `rwlock_rdlock`, `rwlock_wrlock`, `rwlock_unlock`, `__libelf_seterrno`.
- Reads `elf->kind`, `elf->class`, and `elf->state...ehdr`.

Integration role:
- Entry point for obtaining typed ELF headers while enforcing handle kind and class consistency.
- Supports lazy initialization of class for newly created or partially initialized handles.

Risks:
- Lock upgrade is implemented by dropping the read lock and reacquiring write lock, so callers must tolerate the brief race and recheck state (`goto again` does this).
- Returns the stored header pointer directly; mutation safety depends on caller discipline and lock usage.

Study notes:
- The class assignment pattern here recurs in other accessors.
- Invalid class is reported only after lazy initialization opportunity is exhausted.
