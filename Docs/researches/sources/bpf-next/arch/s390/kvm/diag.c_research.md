# Research: sources/bpf-next/arch/s390/kvm/diag.c

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/diag.c`
Implements in-kernel handling for selected s390 `DIAG` instructions intercepted by SIE: page release, page-reference service, time-slice/yield hints, IPL/reset requests, and virtio-ccw hypercalls.

Important symbols/configuration:
- `diag_release_pages()` handles `diag 0x10` by discarding host mappings over guest ranges, with explicit prefix-page splitting.
- `__diag_page_ref_service()` handles `diag 0x258` token/cancel subcodes and populates `vcpu->arch.pfault_*`.
- `__diag_time_slice_end()` / `__diag_time_slice_end_directed()` implement `diag 0x44` and `0x9c` yielding, with forwarding throttled by `diag9c_forwarding_overrun()`.
- `__diag_ipl_functions()` handles `diag 0x308` reset/clear-reset requests and exits to userspace with `KVM_EXIT_S390_RESET`.
- `__diag_virtio_hypercall()` handles `diag 0x500` by writing to `KVM_VIRTIO_CCW_NOTIFY_BUS`.
- `kvm_s390_handle_diag()` is the opcode dispatcher after a problem-state privilege check.

Dependencies and integration role:
- Depends on guest-memory helpers from `gaccess.h`, gmap discard hooks, memslot iteration, and KVM tracing/event/stat infrastructure.
- Feeds into interrupt/intercept handling via `intercept.c -> handle_instruction()`.
- Couples guest architectural behavior to userspace exits (`-EREMOTE`, `-EOPNOTSUPP`) and in-kernel I/O bus delivery.

Risks:
- Prefix handling in `diag_release_pages()` is easy to get wrong because guest real/absolute page 0/1 are remapped around the prefix area.
- `forward_cnt`/`cur_slice` are file-static globals; behavior depends on external throttling config and assumes acceptable global contention.
- Page-reference service must preserve architecture-mandated return codes instead of just failing generically.

Study notes:
- The return-value convention matters: some unhandled cases intentionally bubble to userspace via `-EOPNOTSUPP`.
- For `diag 0x258`, note the split between architectural validation, memslot validation, and pfault state machine updates.
- For `diag 0x308`, this code sets reset flags but leaves actual reset handling to userspace.
