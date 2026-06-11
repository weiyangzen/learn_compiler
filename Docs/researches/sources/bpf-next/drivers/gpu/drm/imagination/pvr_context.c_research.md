# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_context.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_context.c`
Creates, owns, and destroys user GPU contexts. It remaps user priority to internal priority with elevated permission checks for high priority; selects FW object size by context type; copies static context state streams from userspace into FW context layouts; creates type-specific queues; allocates FW objects and device/file xarray IDs; and tears everything down through kref-based release. Dependencies are queues, FW object creation, stream parsers, VM contexts, auth/capability checks, xarrays, and job types; integration role is the bridge from UAPI context creation to firmware/queue resources. Risks: error paths are complex because contexts become externally discoverable before all allocations finish, static-context-state validation is delegated to stream processors, and `pvr_destroy_contexts_for_file()` has tricky list/refcount interplay while unmapping VMs.
