# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_handle_array.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_handle_array.h`
- Purpose: declares the flexible-array handle container and helper API.
- Important symbols: `struct vmci_handle_arr` stores `capacity`, `max_capacity`, `size`, and `entries[] __counted_by(capacity)`; `VMCI_HANDLE_ARRAY_DEFAULT_CAPACITY` is chosen to keep the default allocation small.
- Dependencies: none beyond VMCI handle definitions and standard kernel types.
- Integration role: shared utility header used by context, host notification copyout, and doorbell checkpoint export code.
- Risks: callers must respect `size` rather than `capacity`; changing the struct layout affects all array allocation logic.
- Study notes: the inline `vmci_handle_arr_get_size()` is heavily used in fast-path checks.
