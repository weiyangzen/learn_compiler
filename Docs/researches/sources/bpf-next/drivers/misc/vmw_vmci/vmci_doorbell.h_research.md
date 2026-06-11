# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_doorbell.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_doorbell.h`
- Purpose: exposes doorbell ioctl payload shape, checkpoint layout for doorbell mappings, and core host/guest doorbell helpers.
- Important symbols: `struct vmci_dbell_notify_resource_info` is host ioctl ABI for create/destroy/notify; `struct dbell_cpt_state` is explicitly checkpointed “as is”, making its binary layout compatibility-sensitive.
- Dependencies: includes `vmci_driver.h` for broader driver integration.
- Integration role: small ABI/contract surface between host ioctl layer, context checkpoint code, and doorbell engine.
- Risks: comments explicitly warn that changing `struct dbell_cpt_state` breaks checkpoint compatibility.
- Study notes: only doorbell checkpoint state is represented here; queue-pair notification receive uses different structures elsewhere.
