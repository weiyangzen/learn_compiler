# Research: sources/bpf-next/arch/sparc/kernel/syscalls/syscall.tbl

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/syscalls/syscall.tbl`
- Purpose: declarative SPARC syscall-number map for common, 32-bit, and 64-bit ABIs.
- Important symbols/config: columns are `<nr> <abi> <name> <entry> <compat>`; notable SPARC-only entries include `memory_ordering`, `utrap_install`, `kern_features`, custom execve/exit glue, and many compat overrides.
- Dependencies: consumed by the generator scripts from the neighboring Makefile; referenced assembly/C entrypoints must exist with matching names.
- Integration role: canonical ABI source for syscall numbering, compat/native entry selection, and generated table/header contents.
- Risks/study: duplicated numbers across `32`/`64` ABIs are intentional; table mixes legacy SunOS/NIS placeholders with modern syscalls, so entrypoint mismatches here would be a user-visible ABI break.
