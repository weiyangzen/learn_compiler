# Research: sources/bpf-next/arch/arm64/kvm/sys_regs.h

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/sys_regs.h`
Local header defining the sysreg descriptor model, decode helpers, visibility policy bits, bsearch-based lookup, and convenience macros used to build the trap tables.

- Purpose: provide the shared ABI between trap handlers and register tables.
- Important symbols/configuration: `struct sys_reg_params` is the decoded access tuple; `struct sys_reg_desc` packages encoding, guest trap callback, reset callback, backing `reg` index, userspace accessors, and runtime visibility. `REG_HIDDEN`, `REG_RAZ`, and `REG_USER_WI` define per-register policy overlays.
- Dependencies: relies on generic sysreg encoding macros (`sys_reg_*`), `NR_SYS_REGS`, and `__vcpu_*` accessors from arm64 KVM headers; uses `__inline_bsearch()` via `find_reg()`.
- Integration role: every descriptor table in `sys_regs.c` and VGIC sysreg files is built with `SYS_DESC`, `CP15_SYS_DESC`, `AA32`, `ID_REG_LIMIT_FIELD_ENUM`, and related macros from here.
- Risks: `cmp_sys_reg()` / `find_reg()` assume strict table ordering; `reset_unknown()` writes a conspicuous poison value, so any unexpected exposure points to reset-path bugs; visibility flags affect both guest trap handling and userspace register ABI.
- Study notes: understand `reg_to_encoding()`, `esr_sys64_to_params()`, `esr_cp1x_32_to_params()`, and `find_reg()` first; the rest of the subsystem is mostly data-driven on top of these helpers.
