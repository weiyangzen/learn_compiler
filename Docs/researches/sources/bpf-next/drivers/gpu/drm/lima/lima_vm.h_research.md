# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_vm.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_vm.h`
Purpose: exposes Lima VM constants, page-table geometry, reserved VA window definitions, and the `struct lima_vm` layout. Key configuration is the 4 KiB page size, bucket/table sizing (`LIMA_VM_NUM_PT_PER_BT`, `LIMA_VM_NUM_BT`), and reserved top-of-VA region for DLBU (`LIMA_VA_RESERVE_DLBU`). Integration role: this header is the VM API used by scheduling and BO code; the inline `lima_vm_get/put()` kref helpers show the expected ownership model.
