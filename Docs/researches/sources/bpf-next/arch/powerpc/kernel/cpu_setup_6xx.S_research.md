# Research: sources/bpf-next/arch/powerpc/kernel/cpu_setup_6xx.S

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_setup_6xx.S`
- Purpose: classic Book3S 32-bit CPU setup/save/restore routines for 603/604/7xx/74xx families.
- Important symbols: top-level setup entry points (`__setup_cpu_603`, `__setup_cpu_604`, `__setup_cpu_750*`, `__setup_cpu_7400/7410/745x`), common helpers (`setup_common_caches`, `setup_604_hid0`, `setup_750_7400_hid0`, errata workarounds), and suspend-style state persistence (`__save_cpu_setup`, `__restore_cpu_setup`).
- Dependencies: feature-fixup sections (`BEGIN_FTR_SECTION`, `BEGIN_MMU_FTR_SECTION`), asm offsets (`CPU_SPEC_FEATURES`), SPRs/HID registers, and the shared zero page for `__init_fpu_registers`.
- Integration role: turns caches/FPU/features on, applies per-revision errata workarounds, and preserves/restores non-MMU CPU state across sleep/reset paths.
- Risks/study notes: PVR-based branching is dense and revision-sensitive; `cpu_state_storage` is a single global buffer, which matches old boot/suspend assumptions but is not a general per-CPU state container.
