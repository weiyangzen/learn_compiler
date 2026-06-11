# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_special_masks.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_special_masks.h`
Purpose: field-mask header for the PDMA0 core “special registers” template, covering privilege, ECC, memory-gateway, and global error signaling.

Important symbols/configuration: privilege/security value fields; memory gateway request format (`ADDR`, `MID`, `WNR`, `VLD`); memory count/ECC select/control; ECC error status and address; global APB/ext access error mask and cause bits; spare/security fields.

Dependencies: describes a special-register block that is not shown here as a raw `*_regs.h`, but follows the same template as PCIe/VDEC special blocks.

Integration role: enables software to perform low-level SRAM/ECC tests, inspect access faults, and control privilege/security special-register behavior for PDMA core internals.

Risks: this is privileged maintenance/debug plumbing. ECC inject/clear bits and APB/ext security-error masks can easily hide or create test-only conditions.

Study notes: the `MEM_GW_REQ` encoding is the most structurally informative part; it implies indirect access into internal memories via address/MID/write-valid transactions.
