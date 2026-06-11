# Research: sources/binutils-gdb/bfd/aix5ppc-core.c

Source group: `group-000084-56074428505b`
Grouped report: `Docs/researches/groups/group-000084-56074428505b_research.md`

## `sources/binutils-gdb/bfd/aix5ppc-core.c`
- Purpose: AIX 5 64-bit XCOFF core-file backend for BFD, with a stub fallback when `AIX_5_CORE` is unavailable.
- Important symbols: `xcoff64_core_p` validates the core and synthesizes BFD sections; `xcoff64_core_file_matches_executable_p` compares the executable basename from loader info; `xcoff64_core_file_failing_command` and `xcoff64_core_file_failing_signal` expose crash metadata. `DEFAULT_ARCHITECTURE`/`DEFAULT_MACHINE` fix the file to PowerPC 620-class defaults.
- Dependencies: uses BFD core APIs (`bfd_seek`, `bfd_read`, `bfd_stat`, `bfd_make_section_anyway_with_flags`, `bfd_default_set_arch_mach`), `libbfd.h`, and AIX system headers `<sys/ldr.h>` and `<core.h>`. The implementation is compiled only when `AIX_5_CORE` is defined.
- Integration role: plugs into BFD’s core-file dispatch and exposes `.stack`, `.reg`, optional `.aix-vmx`/`.aix-vsx`, `.ldinfo`, `.data`, and `.vmdata` sections so higher layers can inspect process state from AIX dumps.
- Risks: lots of trust is placed in on-disk offsets and AIX structure layouts; the code adds sanity checks and a NUL terminator to the copied header to reduce fuzzing risk, but the VM-region loop appears to only retain the last `vm_infox` entry before emitting `.vmdata`, so multiple anonymous mappings are not modeled individually.
- Study notes: the `#else` stub path is important for portability; the real logic is highly OS-header-coupled and ABI-sensitive.
