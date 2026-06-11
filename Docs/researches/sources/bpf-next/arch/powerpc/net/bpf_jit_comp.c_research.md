# Research: sources/bpf-next/arch/powerpc/net/bpf_jit_comp.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/net/bpf_jit_comp.c`
Main PPC eBPF JIT compiler and trampoline/text-patching implementation. It manages multi-pass code generation in `bpf_int_jit_compile()`, private per-CPU stack allocation/guarding, final image packing and copy-to-RO text, exception-table fixup creation, feature-capability reporting, trampoline allocation/protection, BPF trampoline code emission (`__arch_prepare_bpf_trampoline()` plus helpers), and runtime text poking for attaching/detaching trampolines to BPF programs (`bpf_arch_text_poke()`).

Dependencies are broad: BPF core/verifier/trampoline APIs, PPC text patching and cache flush helpers, module loader pack allocators, kernel ftrace ABI details, PPC64-vs-PPC32 ABI handling, and macros from `bpf_jit.h`. Integration role is the architecture backend for JITed eBPF execution and BPF trampolines on PPC. Risks are concentrated in pass convergence, branch-range handling, RO/RW image duality, private-stack overflow detection only happening on free, and very delicate text-patching order for out-of-line stubs and long-branch trampolines.
