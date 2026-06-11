# Research: sources/bpf-next/arch/powerpc/kvm/booke_interrupts.S

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/booke_interrupts.S`
- Purpose: low-level BookE assembly path for guest entry, guest exit, and per-exception stubs that save guest state, capture trap metadata, and tail-call into `kvmppc_handle_exit()`.
- Important symbols: `KVM_HANDLER`/`KVM_DBG_HANDLER` macros generate IVOR handlers; `kvmppc_resume_host` is the common host-resume path; `__kvmppc_vcpu_run` restores guest state and executes `rfi`; `kvmppc_booke_handler_addr` exports the handler address table used by initialization code.
- Integration role: tightly coupled to `booke.c` and structure offsets from `asm-offsets.h`; it is the concrete implementation behind `kvmppc_booke_handlers` copied into a synthetic IVPR region at init time.
- Dependencies: assumes exact `VCPU_*` offset layout, uses BookE SPRs directly, calls the C exit handler, and conditionally saves SPE state; debug handling has a special path to distinguish host-path versus guest-path debug interrupts.
- Risks: extremely ABI-sensitive. Comments already note dangerous assumptions such as Linux IVPR being `0xc0000000`, the need to avoid faults after IVPR switch, and a small debug-event window around DBSR clearing.
- Study notes: follow the register save/restore protocol rather than the whole file linearly. There are three key phases: trap stub capture, `kvmppc_handle_exit()` callout, and guest re-entry with IVPR/PID/MSR restoration.
