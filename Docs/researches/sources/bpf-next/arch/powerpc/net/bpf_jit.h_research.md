# Research: sources/bpf-next/arch/powerpc/net/bpf_jit.h

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/net/bpf_jit.h`
Header for the PPC eBPF JIT backend. It defines instruction-emission macros (`EMIT`, `PPC_JMP`, `PPC_BCC*`, `PPC_LI32/64`), ABI-size constants, branch condition encoding, feature bits like `SEEN_FUNC`/`SEEN_TAILCALL`, private-stack guard constants, and the central `codegen_context` that tracks emitted size, seen registers, stack layout, exception metadata, arena bases, and private stack usage.

Dependencies are PPC opcode helpers, ABI configuration (`CONFIG_PPC64_ELF_ABI_V1`), and BPF JIT core types. Integration role is foundational shared infrastructure for both the main JIT compiler and trampoline generation. Study note: dummy passes deliberately over-account for worst-case instruction count so later real passes can converge safely.
