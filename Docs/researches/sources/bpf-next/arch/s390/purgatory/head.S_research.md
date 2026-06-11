# Research: sources/bpf-next/arch/s390/purgatory/head.S

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/purgatory/head.S`
Assembly entrypoint for the code that runs between kernels during s390 kexec/crash-kexec. Core logic saves registers, verifies the SHA-256 digest, optionally returns to the old kernel on verification-only crash-kexec entry, otherwise swaps crash memory around itself using `MEMCPY`/`MEMSWAP`, and finally boots the new kernel with `diag 0x308`; dependencies are symbol slots populated from C/linker state and s390 low-level instructions/macros. Integration role is the executable control flow for purgatory; risks are self-relocation correctness, crash-memory swap boundaries, and delicate calling conventions around `%r2` and preserved state. Study note: there are two execution bases, `.base_crash` and `.base_dst`.
