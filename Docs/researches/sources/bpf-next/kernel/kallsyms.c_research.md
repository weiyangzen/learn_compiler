# Research: sources/bpf-next/kernel/kallsyms.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kallsyms.c`
- Purpose: in-kernel symbol-name service for address-to-name lookup, name-to-address lookup, `/proc/kallsyms`, and BPF iterator exposure.
- Important symbols/configuration: compressed-name decode in `kallsyms_expand_symbol()` and `kallsyms_get_symbol_type()`; symbol-index helpers `get_symbol_offset()`, `get_symbol_seq()`, `kallsyms_sym_address()`; lookup APIs `kallsyms_lookup_name()`, `kallsyms_lookup()`, `lookup_symbol_name()`, `kallsyms_lookup_size_offset()`; formatting helpers `sprint_symbol*()`/`sprint_backtrace*()`; iterator state `struct kallsym_iter` plus seq ops. `CONFIG_STACKTRACE_BUILD_ID`, `CONFIG_BPF_SYSCALL`, `CONFIG_KALLSYMS_ALL`, and `CONFIG_KGDB_KDB` add paths.
- Dependencies: generated tables from `kallsyms_internal.h`; module/BPF/ftrace/kprobe lookup helpers; procfs and seq_file; credential-based `kallsyms_show_value()`.
- Integration role: common backend for oops decoding, stack traces, symbol resolution, `/proc/kallsyms`, debuggers, and BPF iterators.
- Risks: correctness depends on multiple sorted/compressed data invariants: `kallsyms_offsets`, `kallsyms_names`, and `kallsyms_seqs_of_names` must stay consistent with the build-time generator. Alias symbols at the same address are handled specially in `get_symbol_pos()`. Module symbol lifetime assumptions rely on “valid until reschedule” conventions and RCU.
- Study notes: the two-level name lookup is easy to miss: binary search is over `kallsyms_seqs_of_names`, then decompression uses offsets into `kallsyms_names`. `/proc/kallsyms` iteration is not just core-kernel symbols; it extends into module, ftrace, BPF, and kprobe pseudo-symbol spaces.
