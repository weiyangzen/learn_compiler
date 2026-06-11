# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v15_0.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v15_0.c`
Purpose: early PSP v15 backend for IP 15.0.0, limited to TOC+TA microcode init and ring operations.

Important symbols/configuration: microcode init only loads TOC and TA. Non-SR-IOV ring paths use `regMPASP_PCRU1_MPASP_C2PMSG_*` registers instead of the older direct MPASP namespace, while VF paths still use `regMPASP_SMN_C2PMSG_*`.

Dependencies/integration: plugs into `psp_funcs` with a small surface area and depends on the same mailbox protocol constants as earlier generations.

Risks/study notes: the header guard/function names are `*_0_*`, but the filename is `psp_v15_0.c`; mapping file/module identity needs care. This backend omits bootloader hooks entirely, suggesting either a different initialization path elsewhere or intentionally reduced visible scope.
