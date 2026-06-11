# Research: sources/bpf-next/arch/x86/kvm/smm.c

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/smm.c`
- Purpose: implements SMM entry/exit state save/restore, including SMRAM layout validation, vCPU mode transitions, and RSM restoration logic for 32-bit and 64-bit guests.
- Important symbols: compile-time/boot-time offset checks via `check_smram_offsets()`, state savers `enter_smm_save_state_{32,64}()`, `enter_smm()`, `kvm_smm_changed()`, `process_smi()`, restoration helpers `rsm_load_state_{32,64}()`, `rsm_enter_protected_mode()`, and `emulator_leave_smm()`.
- Dependencies/integration: depends on segment/register accessors, vendor hooks (`enter_smm`, `leave_smm`, interrupt shadow, NMI mask, descriptor table getters/setters), SMRAM structs from `smm.h`, MMU context reset, and guest capabilities like long mode and shadow stack.
- Risks: SMM transitions touch nearly every architectural state component. The 64-bit exit path has delicate ordering for `CR0/CR4/EFER`; comments explicitly note flawed interaction with nested guest mode on RSM. Failures often escalate to VM death or unhandleable emulation.
- Study notes: treat entry and exit as mirror images with mode-staging in between. The offset checker is important because the SMRAM image is an ABI.
