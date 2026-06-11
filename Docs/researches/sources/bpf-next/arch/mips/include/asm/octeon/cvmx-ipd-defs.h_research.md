# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ipd-defs.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ipd-defs.h`
- Purpose: very large register map for the IPD receive pipeline: buffer skip settings, backpressure, RED/QoS, pointer FIFOs, interrupts, packet/WQE pointers, ECC, and packet accounting.
- Important symbols: address macros for `CVMX_IPD_CTL_STATUS`, `WQE_FPA_QUEUE`, `PACKET_MBUFF_SIZE`, `1ST/NOT_1ST_MBUFF_SKIP`, `PORTX_BP_PAGE_CNT`, `QOSX_RED_MARKS`, `RED_*`, FIFO control registers, and numerous counters; unions model the corresponding CSRs with extensive family variants.
- Dependencies/integration: depends on `CVMX_ADD_IO_SEG` and chip/family selection done by consumers; helper initialization and packet receive code would use these definitions to program the ingress data path.
- Integration role: this is the ABI backbone for configuring Octeon ingress buffering, WQE generation, RED/backpressure policy, and diagnosing receive-path faults.
- Risks/study notes: there are many chip-specific control/status differences, especially in `cvmx_ipd_ctl_status` and interrupt/ECC layouts; field names encode behavior tightly coupled to buffer topology (`NO_WPTR`, `skip_sz`, `back`, `pbp_en`, RED thresholds), so this file is best studied together with WQE/buffer consumers and helper init code.
