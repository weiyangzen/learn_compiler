# Research: sources/bpf-next/arch/x86/kernel/cpu/mkcapflags.sh

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mkcapflags.sh`
Shell generator that builds C arrays of x86 feature/bug/VMX feature names from preprocessor `#define` lines in feature headers. `dump_array()` extracts quoted comments, lowercases them, and emits designated initializers for `x86_cap_flags`, `x86_bug_flags`, and optionally `x86_vmx_flags`. Dependencies are standard POSIX shell tools (`sed`, `wc`, `printf`, `tr`) and the exact comment format in the input headers. Risk is format fragility: if header comments or spacing conventions change, names silently disappear from the generated arrays.
