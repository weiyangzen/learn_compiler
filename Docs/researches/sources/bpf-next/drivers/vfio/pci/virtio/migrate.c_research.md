# Research: sources/bpf-next/drivers/vfio/pci/virtio/migrate.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/virtio/migrate.c`
- Purpose: implements VFIO migration uAPI for virtio VFs using virtio admin “device parts” objects, including stop-copy, pre-copy, resume, and P2P sub-states.
- Important symbols: buffer/page helpers around `struct virtiovf_data_buffer`; migration file implementations `virtiovf_save_fops` and `virtiovf_resume_fops`; state machine drivers `virtiovf_pci_set_device_state()`, `virtiovf_pci_step_device_state_locked()`, `virtiovf_pci_get_device_state()`, `virtiovf_pci_get_data_size()`.
- Save path: creates GET-type admin object IDs, fetches device-parts size/data into SG-backed buffers, prepends `struct virtiovf_migration_header`, and exposes a stream file; pre-copy uses rate-limited metadata polling and returns `-ENOMSG` as temporary EOF.
- Resume path: creates SET-type admin objects, parses stream headers, accumulates chunk data into SG buffers prefixed with a resource-object command header, then pushes chunks with `virtio_pci_admin_dev_parts_set()`.
- Reset/locking integration: `deferred_reset` plus `state_mutex`/`reset_lock` avoid ABBA deadlocks with higher VFIO reset flows; reset completion disables active migration FDs and returns migration state to running.
- Risks/study notes: this is the densest logic in the subset; correctness depends on synchronized transitions among VFIO migration states, per-file stream states, SG bookkeeping, and admin object lifetime. The file format is explicitly kernel-defined and tagged for forward compatibility, so header/tag handling is ABI-relevant.
