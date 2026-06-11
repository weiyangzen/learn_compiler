# Research: sources/bpf-next/arch/powerpc/include/asm/setjmp.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/setjmp.h`
- Simple non-local jump ABI declaration.
- It fixes `JMP_BUF_LEN` at 23, typedefs `jmp_buf`, and declares `setjmp()` / `longjmp()` with the expected `returns_twice` / `noreturn` attributes.
- Integration role is low-level PPC support for internal users needing non-local control transfer.
- Study note: the buffer is architecture-sized, so any assembly/C implementation must match this exact register-save contract.
