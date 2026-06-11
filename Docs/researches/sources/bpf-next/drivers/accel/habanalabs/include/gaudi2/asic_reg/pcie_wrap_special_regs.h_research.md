# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_wrap_special_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_wrap_special_regs.h`
Purpose: special-register companion block for the PCIe wrapper.

Important symbols/configuration: same template as VDEC special regs: `GLBL_PRIV_*`, memory gateway and ECC controls/status, global error mask/address/cause, spare regs, `GLBL_SEC_*`.

Dependencies: closely tied to `pcie_wrap_regs.h`; no field-mask file is included in this prompt.

Integration role: likely supports privileged provisioning, ECC management, and access-fault reporting for wrapper-local memories/registers.

Risks: security/ECC configuration without field documentation is error-prone. Because this sits at the PCIe wrapper boundary, faults here may affect host accessibility.

Study notes: another instance of the shared “special_regs” pattern used across Gaudi2 IP blocks.
