# Research: sources/bpf-next/tools/lib/bpf/bpf_helpers.h

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf_helpers.h`
- Purpose: primary helper/macro header for authoring BPF programs. It wraps helper definitions, ELF section placement, verifier-friendly control-flow/iteration patterns, printk helpers, CO-RE-adjacent attributes, and typed trampoline/kprobe/syscall program declarations.
- Important symbols/configuration: section and type-declaration helpers `SEC`, `__uint`, `__type`, `__array`, `__ulong`; BPF-side attributes like `__hidden`, `__kconfig`, `__ksym`, `__kptr`, `__uptr`, `__arg_*`; verifier/compiler barriers `barrier`, `barrier_var`, `__bpf_unreachable`; tail-call helper `bpf_tail_call_static`; formatted output wrappers `BPF_SEQ_PRINTF`, `BPF_SNPRINTF`, `bpf_printk`, `bpf_stream_printk`; iterator/loop macros `bpf_for_each`, `bpf_for`, `bpf_repeat`; typed program declaration macros `BPF_PROG`, `BPF_PROG2`, `BPF_KPROBE`, `BPF_KRETPROBE`, `BPF_KSYSCALL`, `BPF_UPROBE`, `BPF_URETPROBE`.
- Dependencies: `bpf_helper_defs.h` must already have compatible kernel scalar typedefs available; some macros assume Clang/GCC extensions, BTF tags, cleanup attributes, or `__bpf__` target compilation.
- Integration role: this is the ergonomic front door for writing libbpf-style BPF C source. It standardizes section naming, typed context decoding, and convenience wrappers around raw helpers so libbpf can later recognize ELF layout and relocation metadata.
- Risks: heavy use of compiler extensions and macro metaprogramming makes diagnostics opaque; some helpers are gated by compiler/version/target checks; many constructs are BPF-target-specific and unsuitable for normal host C compilation; section/attribute misuse directly affects libbpf loader behavior.
- Study notes: this header divides into three themes: ELF/layout helpers, verifier/compiler control helpers, and typed frontends over raw context arrays or `pt_regs`. `BPF_PROG2` exists specifically because trampoline arguments larger than 8 bytes occupy multiple u64 slots.
