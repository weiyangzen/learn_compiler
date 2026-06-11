# Research: sources/bpf-next/include/linux/firmware/intel/stratix10-smc.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/intel/stratix10-smc.h`
- Purpose: detailed SMC protocol definition for Intel/Altera Stratix10 secure firmware services.
- Important symbols: macros to build SIP SMC IDs (`INTEL_SIP_SMC_*_CALL_VAL`), global status codes, and a large catalog of function IDs/macros for FPGA config, register access, RSU, mailbox, FCS crypto/auth, HWMON, and async polling.
- Dependencies/integration: shared ABI between kernel EL1 drivers and out-of-tree/firmware EL3 monitor code; relies on ARM SMCCC conventions.
- Risks/study notes: this is essentially a protocol spec encoded as C macros/comments, so field/register semantics are the core content. Physical-address passing is explicit. Async vs fast/std-call distinction matters for driver design. Typos in comments exist but the numeric interface is what matters.
