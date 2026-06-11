# Research: sources/bpf-next/tools/lib/bpf/bpf_tracing.h

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf_tracing.h`
- Purpose: architecture-aware tracing convenience layer for BPF programs. It maps `struct pt_regs` register layouts and syscall calling conventions into portable macros and typed probe wrappers.
- Important symbols/configuration: target detection via `__TARGET_ARCH_*` or compiler architecture macros; per-arch register mappings such as `__PT_PARMn_REG`, `__PT_PARMn_SYSCALL_REG`, return/IP/SP/FP/RC registers; generic accessors `PT_REGS_PARMn`, `PT_REGS_*_CORE`, syscall variants, and `PT_REGS_SYSCALL_REGS`; return-address helpers `BPF_KPROBE_READ_RET_IP`/`BPF_KRETPROBE_READ_RET_IP`; typed wrapper macros `BPF_KPROBE`, `BPF_KRETPROBE`, `BPF_KSYSCALL`, `BPF_UPROBE`, `BPF_URETPROBE`.
- Dependencies: `bpf_helpers.h`; CO-RE helpers indirectly through `BPF_CORE_READ`; target-specific user/kernel pt_regs type names expected from surrounding headers or generated `vmlinux.h`.
- Integration role: lets one BPF tracing source compile across many architectures while still decoding probe/syscall arguments correctly. It is the tracing-side counterpart to `bpf_helpers.h`’s generic program wrappers.
- Risks: portability depends on selecting the correct target arch macro and on the visible `pt_regs`/`user_pt_regs` layout matching the real kernel ABI; syscall-wrapper handling is tricky and bifurcated between direct register access and CO-RE reads; some architectures mark unsupported registers/macros, so wrong wrapper use can silently become compile-time traps.
- Study notes: the file is mostly ABI knowledge encoded as macros. Read it in layers: target selection, per-arch register definitions, generic accessor unification, then high-level probe wrapper macros. `BPF_KSYSCALL` is the most subtle piece because it branches on `LINUX_HAS_SYSCALL_WRAPPER` and combines kconfig externs with CO-RE reads.
