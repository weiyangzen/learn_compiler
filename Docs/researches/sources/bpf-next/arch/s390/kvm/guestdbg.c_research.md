# Research: sources/bpf-next/arch/s390/kvm/guestdbg.c

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/guestdbg.c`
Implements KVM/s390 guest debugging support around PER events: hardware breakpoints/watchpoints import, guest PER register patching, event filtering, and debug-exit preparation.

Important symbols/configuration:
- Range handling: `extend_address_range()` merges watched ranges, including wraparound intervals.
- PER setup: `enable_all_hw_bp()`, `enable_all_hw_wp()`, `kvm_s390_backup_guest_per_regs()`, `kvm_s390_restore_guest_per_regs()`, `kvm_s390_patch_guest_per_regs()`.
- Userspace debug import/cleanup: `kvm_s390_import_bp_data()`, `kvm_s390_clear_bp_data()`, plus `__import_wp_info()`.
- Event classification: `find_hw_bp()`, `any_wp_changed()`, `debug_exit_required()`, `per_fetched_addr()`, `filter_guest_per_event()`.
- Main handlers: `kvm_s390_handle_per_ifetch_icpt()` and `kvm_s390_handle_per_event()`.

Dependencies and integration role:
- Uses guest access helpers from `gaccess.h` to fetch instruction bytes and watchpoint contents.
- Consumed from `intercept.c` when PER-related program interrupts or ifetch intercept status are present.
- Bridges generic KVM guest debug config (`struct kvm_guest_debug`) into s390 PER register programming and exit metadata.

Risks:
- Watchpoint change detection allocates and rereads guest memory on demand; failures silently skip detection in some cases.
- Breakpoint matching around EXECUTE/EXECUTE RELATIVE LONG is tricky; `per_fetched_addr()` reconstructs fetched instruction address manually.
- Some TODOs remain around guest PER enablement and altered-address filtering.

Study notes:
- Distinguish host-requested debug exits from guest-visible PER injections; the file tries to support both simultaneously.
- `last_bp` is used to suppress duplicate breakpoint exits when PER reports overlapping PC/PER-address cases.
- The code heavily depends on CR9/CR10/CR11 PER semantics.
