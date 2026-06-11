# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic2_qm0_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic2_qm0_regs.h`
Purpose: auto-generated register-offset header for Gaudi `NIC2_QM0` QMAN. Like the other files, it is a pure hardware-address manifest.

Important symbols/configuration: identical register families and indexing scheme to the `NIC1` headers, but relocated to the `NIC2_QM0` base window starting at `0xD60000`. Notable anchor ranges are `GLBL_*` near `0xD60000`, `CQ_*` around `0xD60110+`, `CP_*` around `0xD60228+`, `ARB_*` from `0xD60A00`, and final diagnostics/error/mem-init registers ending at `0xD60D00`.

Dependencies/integration role: intended for low-level accelerator/NIC driver code that configures queues, completion handling, command processing, and arbitration for this specific queue-manager instance. No other dependencies are visible in-file.

Risks/study notes: because the layout matches other instances exactly, bugs are likely to be copy/paste instance-selection errors rather than semantic misunderstandings. This header alone does not reveal bit meanings or reset values, so it is useful mainly for mapping driver access sites to hardware sub-blocks.
