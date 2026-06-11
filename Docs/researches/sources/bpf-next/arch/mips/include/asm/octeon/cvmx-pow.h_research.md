# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pow.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pow.h`
Purpose: high-level Octeon POW/Packet Order Work API plus the full ABI for POW load/store request and response formats. Important symbols: `enum cvmx_pow_tag_type`, `cvmx_pow_tag_op_t`, `cvmx_pow_tag_req_t`, `cvmx_pow_load_addr_t`, `cvmx_pow_tag_load_resp_t`, and inline APIs such as `cvmx_pow_work_request_*`, `cvmx_pow_tag_sw*`, `cvmx_pow_desched`, `cvmx_pow_work_submit`, and tag helpers (`CVMX_TAG_SW_BITS`, `cvmx_pow_tag_compose`).

Dependencies/integration: builds on `cvmx-pow-defs.h`, `cvmx-scratch.h`, `cvmx-wqe.h`, and core I/O helpers/macros from the wider CVMX layer (`cvmx_read_csr`, `cvmx_write_io`, `cvmx_send_single`, `CVMX_SYNCWS`, `CVMX_IO_SEG`, device IDs). Risks/study notes: correctness depends on subtle POW state rules; many APIs have `_nocheck` variants that assume no pending switch, NULL/NULL_NULL transitions are constrained, async work responses depend on scratchpad layout, and the bitfield unions are ABI-critical for endianness and hardware revision behavior.
