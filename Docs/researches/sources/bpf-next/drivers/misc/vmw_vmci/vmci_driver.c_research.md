# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_driver.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_driver.c`
- Purpose: module-level orchestration for VMCI host/guest personalities and vsock transport callback registration.
- Important symbols: module params `disable_host` and `disable_guest`; `vmci_get_context_id()` chooses host vs guest context identity; `vmci_register_vsock_callback()` and `vmci_call_vsock_callback()` manage one registered callback with host-side one-shot semantics; `vmci_drv_init/exit` initialize event core then guest/host personalities.
- Dependencies: calls into `vmci_event_*`, `vmci_guest_*`, and `vmci_host_*`.
- Integration role: top-level glue that decides which personalities are live and exposes shared context ID semantics to the rest of the driver family.
- Risks: effective context identity depends on personality activation order/state; the vsock callback path has special host deduplication state (`vmci_vsock_cb_host_called`) that matters during dynamic activation.
- Study notes: module init only fails if both personalities are unavailable; event core is initialized before either personality.
