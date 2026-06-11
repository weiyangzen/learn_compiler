# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ipd.h

Source group: `group-000778-458c3acf7101`
Grouped report: `Docs/researches/groups/group-000778-458c3acf7101_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ipd.h`
- Purpose: thin inline control layer for the OCTEON IPD (Input Packet Data) block. It exposes setup, enable/disable, and shutdown-time pointer draining for packet/WQE buffering.
- Important symbols: `enum cvmx_ipd_mode` selects where packet blocks are cached (`STT`, `STF`, hybrid first-block modes). `CVMX_ENABLE_LEN_M8_FIX` gates a model-specific length fix. `cvmx_ipd_config()`, `cvmx_ipd_enable()`, `cvmx_ipd_disable()`, and `cvmx_ipd_free_ptr()` are the operational entry points.
- Dependencies: includes `octeon-feature.h`, `cvmx-ipd-defs.h`, and `cvmx-pip-defs.h`; relies on CSR access helpers (`cvmx_read_csr`, `cvmx_write_csr`), model/feature probes (`OCTEON_IS_MODEL`, `octeon_has_feature`), FPA pool helpers, and pointer conversion helpers defined elsewhere.
- Integration role: bridges generated/low-level CSR definitions to runtime setup code. `cvmx_ipd_config()` programs skip sizes, mbuf size, back pointers, WQE pool, and control flags; `cvmx_ipd_free_ptr()` is cleanup logic for reclaiming prefetched packet/WQE buffers before pool shutdown.
- Risks: almost no argument validation despite comments requiring relationships like `first_back == first_mbuff_skip / 128`; direct CSR mutation can race if multiple users touch IPD concurrently; cleanup path is heavily model-specific and easy to misapply; hard-coded pool choice changes when `no_wptr` is set.
- Study notes: `cvmx_ipd_free_ptr()` is the most behavior-rich part. It walks multiple IPD FIFOs, frees physical pointers back to FPA pools, then resets both IPD and PIP, so it is effectively a hardware drain-and-reset sequence.
