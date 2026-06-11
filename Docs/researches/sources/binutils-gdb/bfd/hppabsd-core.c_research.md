# Research: sources/binutils-gdb/bfd/hppabsd-core.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hppabsd-core.c`
- Purpose: standalone BFD backend for HPPA BSD-style core files whose layout differs enough from both traditional and HP-UX formats.
- Important symbols/configuration: `hppabsd_core_struct` stores signal, command, and `.data/.stack/.reg` sections; `make_bfd_asection` builds sections; `hppabsd_core_core_file_p` validates `struct user`, derives runtime page size from `u.u_pcb.pcb_pgsz`, checks file size consistency, then constructs sections and fills tdata; `core_hppabsd_vec` registers the target.
- Dependencies: BFD internals (`bfd_read`, `bfd_stat`, `bfd_make_section_with_flags`, `bfd_section_list_clear`), HPPA BSD headers such as `<machine/vmparam.h>`, `<machine/reg.h>`, `<sys/user.h>`.
- Integration role: plugs into the BFD target vector table as a read-only core-file format; exposes failing command/signal callbacks via the core jump table.
- Risks: many hard-coded structural assumptions (`u_dsize`, `u_ssize`, `KSTAKSIZE`, `USIZE`, section alignment `2`); file-size sanity check compares both `NBPG` and runtime `clicksz`, implying known PA 1.0 vs 1.1 mismatch hazards.
- Study notes: `swap_abort` and the `NO_GET/NO_PUT` hooks deliberately make this target non-swappable; it is a parser/view of existing native-format core files, not a general binary format backend.
