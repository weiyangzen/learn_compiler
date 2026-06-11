# Research: sources/bpf-next/include/xen/interface/callback.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/interface/callback.h`
Public Xen callback registration ABI: callback type IDs, event-masking flag, and `callback_register`/`callback_unregister` structs for the `callback_op` hypercall. Integration is hypervisor ABI only; study note is to treat it as immutable wire format, especially around architecture-specific callback meanings and unregister limitations.
