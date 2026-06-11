# Research: sources/bpf-next/drivers/infiniband/core/opa_smi.h

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/opa_smi.h`
- Purpose: private OPA SMI helper declarations and inline local-handling predicates for directed-route SMPs.
- Important symbols/config:
  - Declares OPA-specific DR helpers: `opa_smi_handle_dr_smp_recv`, `opa_smi_get_fwd_port`, `opa_smi_check_forward_dr_smp`, `opa_smi_handle_dr_smp_send`.
  - Inline `opa_smi_check_local_smp()` and `opa_smi_check_local_returning_smp()` determine when a DR SMP should be handed to local `device->ops.process_mad`.
- Dependencies:
  - Public IB/OPA SMI headers plus local `smi.h` enums (`smi_action`, `smi_forward_action`).
- Integration role:
  - Used by `mad.c` to branch between IB and OPA SMP handling for send and receive paths.
- Risks:
  - Inline rules encode OPA spec-derived hop-pointer semantics; any mismatch with actual wire rules would misroute DR SMPs between forwarding and local handling.
- Study notes:
  - This header is small but behaviorally important because `mad.c` uses these predicates to decide whether an outgoing or incoming OPA DR SMP is locally consumed, forwarded, or discarded.
