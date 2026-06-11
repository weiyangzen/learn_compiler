# Research: sources/bpf-next/drivers/iommu/amd/nested.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/amd/nested.c`
Purpose: AMD nested-domain implementation for iommufd/vIOMMU, validating guest-provided DTE fragments and mapping guest domain IDs onto host domain IDs.

Important symbols/configuration:
- `validate_gdte_nested()` enforces allowed guest DTE fields: no host mode/TRP, valid guest paging mode, nonzero GCR3 when `V|GV`, reserved `GLX!=3`, host support for 5-level GPT.
- `amd_iommu_alloc_domain_nested()` copies `IOMMU_HWPT_DATA_AMD_GUEST` from userspace, validates it, and creates/looks up `guest_domain_mapping_info` in `aviommu->gdomid_array`.
- `set_dte_nested()` combines parent S2/v1 host table info with guest DTE guest-translation fields.
- `nested_attach_device()` updates the device’s DTE directly; it rejects devices with PASID already enabled.
- `nested_domain_free()` decrements mapping refcount, removes xarray entry when last user exits, and frees the allocated host domain ID.

Dependencies:
- iommufd vIOMMU plumbing from `iommufd.c`, AMD DTE helpers from `iommu.c`, xarray/refcount APIs, userspace copy helpers.

Integration role:
- Extends the parent protection domain model so a single vIOMMU can create guest-visible nested domains with stable guest-to-host domain ID translation.
- The parent domain’s S2 mapping remains authoritative; guest DTE fields only supply stage-1/nested metadata.

Risks:
- gDomID to hDomID lifetime is shared across nested domains; refcount/xarray correctness is central.
- `nested_attach_device()` only rewrites the DTE and does not do the broader attach flow from `iommu.c`; callers must ensure surrounding state is already compatible.
- Validation is conservative but must stay synchronized with DTE layout definitions.

Study notes:
- The key concept is avoiding TLB tag aliasing by translating guest DomIDs into unique host DomIDs within each vIOMMU.
