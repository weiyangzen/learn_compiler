# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_route.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_route.c`
- Purpose: centralized route decision engine for datagrams based on source/destination handles, whether a send came from VMX/guest, and which personalities are active.
- Important symbols: `vmci_route()` returns `VMCI_ROUTE_AS_HOST`, `VMCI_ROUTE_AS_GUEST`, or error after considering destination context (hypervisor, host, guest), source validity, and active host/guest devices.
- Dependencies: uses `vmci_host_code_active`, `vmci_guest_code_active`, `vmci_get_context_id`, and `vmci_ctx_exists`.
- Integration role: policy gate in front of datagram dispatch and queue-pair allocation route choice.
- Risks: host-context routing intentionally prefers guest transport in some mixed host+guest cases to remove ambiguity; VM-to-VM blocking is partly here and partly rechecked in dispatch.
- Study notes: source context may be rewritten from `VMCI_INVALID_ID` to the current context as part of routing, so callers must treat routing as mutating input.
