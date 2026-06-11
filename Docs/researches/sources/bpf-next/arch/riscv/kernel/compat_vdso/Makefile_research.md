# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/Makefile

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/Makefile`
- Purpose: builds the 32-bit compat VDSO shared object, symbol export list, linker script, and generated offsets header.
- Important symbols/config: `compat_vdso-syms`, `COMPAT_CC_FLAGS`, `COMPAT_LD_FLAGS`, explicit ISA flag handling for toolchains lacking implicit `zicsr/zifencei`, `gen_compat_vdsosym`.
- Dependencies: host `CC/LD/NM/OBJCOPY`, shared VDSO assembly sources, helper script `gen_compat_vdso_offsets.sh`.
- Integration role: produces `compat_vdso.so`, stripped image, and `include/generated/compat_vdso-offsets.h` used by kernel code locating compat VDSO symbols.
- Risks: build is toolchain-sensitive; explicit ISA flags and disabled RISC-V attributes are workarounds for binutils/toolchain behavior.
- Study notes: only `rt_sigreturn`, `getcpu`, and `flush_icache` are exported as public compat VDSO symbols.
