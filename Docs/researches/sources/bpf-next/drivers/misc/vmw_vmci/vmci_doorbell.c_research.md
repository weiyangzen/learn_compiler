# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_doorbell.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_doorbell.c`
- Purpose: manages doorbell resources, notify-index allocation, hypervisor link/unlink messages, and callback dispatch for host-side doorbells plus notification bitmap scanning for guest personality.
- Important symbols: `struct dbell_entry` combines resource identity, hashed notify index, callback/work item, privilege flags, and `active` state; `dbell_index_table_add/remove/find` maintain the notify-index hash; `vmci_doorbell_create/destroy` manage resource lifetime; `vmci_dbell_host_context_notify` dispatches host notifications; `vmci_dbell_scan_notification_entries` processes guest bitmap bits.
- Dependencies: uses `vmci_resource_*`, `vmci_send_datagram()` to link/unlink/register bitmap with hypervisor, and `vmci_context_get_priv_flags()` for guest doorbell privilege derivation.
- Integration role: doorbells are the lightweight notification plane alongside datagrams; guest interrupt handling feeds bitmap bits here, and host ioctl/context code uses doorbell registration/notify helpers.
- Risks: index allocation tries to reuse scarce page-sized bitmap slots with a mix of recycling and round-robin, so correctness depends on the table lock; delayed callbacks require careful refcount handling; destroy tolerates hypervisor unlink mismatch after guest state loss.
- Study notes: this code distinguishes “registered doorbell resource” from “linked notify bitmap entry”; both must exist for guest-side notifications to work end-to-end.
