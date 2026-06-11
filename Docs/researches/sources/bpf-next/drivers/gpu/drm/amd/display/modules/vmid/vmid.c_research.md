# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/vmid/vmid.c

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/vmid/vmid.c`
Purpose: small VMID allocator/cache for display code, mapping a page table base (`ptb`) to a display VM context ID and programming DC when a new mapping is needed.

Important symbols/configuration: `struct core_vmid` wraps public `mod_vmid`, tracks `dc`, `num_vmid`, `num_vmids_available`, `ptb_assigned_to_vmid[MAX_VMID]`, and a copied `base_config`. `mod_vmid_get_for_ptb()` is the main entrypoint: PTB `0` is hard-wired to VMID `0`, otherwise it reuses an existing VMID or allocates/programs one via `dc_setup_vm_context()`. `evict_vmids()` consults `dc_get_vmid_use_vector()` and clears unused entries. `mod_vmid_reset()`, `mod_vmid_create()`, and `mod_vmid_destroy()` manage lifecycle.

Dependencies: `mod_vmid.h`, DC helpers (`dc_get_vmid_use_vector`, `dc_setup_vm_context`), kernel allocation/free helpers, `ASSERT`, `memset`, and `MAX_VMID`.

Integration role: sits between display address-space setup and DC hardware VM context programming; it keeps a software PTB-to-VMID table aligned with hardware usage.

Risks: `mod_vmid_create()` rejects `num_vmid <= 1` but does not clamp/check `num_vmid <= MAX_VMID`, while several loops iterate to `num_vmid` and index `ptb_assigned_to_vmid`, so oversized input would overrun the table. No locking is visible, so concurrent callers would race table/accounting updates. `num_vmids_available` is bookkeeping-only and assumes callers do not double-clear/double-add entries.

Study notes: VMID `0` is treated as the physical-address context; allocatable VMIDs start at `1`. New PTBs inherit `base_config` and only override `page_table_base_addr`.
