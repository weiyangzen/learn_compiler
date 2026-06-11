# Research: sources/bpf-next/drivers/edac/octeon_edac-l2c.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/octeon_edac-l2c.c`
- Purpose: Cavium Octeon L2 cache EDAC driver, polling hardware error CSRs and reporting corrected/uncorrected tag/data errors.
- Important symbols:
  - OCTEON1 path: `octeon_l2c_poll_oct1()` reads `CVMX_L2T_ERR` and `CVMX_L2D_ERR`.
  - OCTEON2 path: `_octeon_l2c_poll_oct2()` / `octeon_l2c_poll_oct2()` read per-TAD `CVMX_L2C_ERR_TDTX()` and `CVMX_L2C_ERR_TTGX()`.
  - `octeon_l2c_probe()` selects handler based on `OCTEON_IS_OCTEON1PLUS()` and allocates an `edac_device_ctl_info` with blocks “Tags” and “Data”.
- Dependencies: Octeon CSR access (`cvmx_read_csr/cvmx_write_csr`), platform bus, and EDAC device API.
- Integration role: a polling-only platform EDAC device named `octeon_l2c_edac`.
- Risks:
  - In probe, the OCTEON1 setup writes `l2d_err.u64` back to `CVMX_L2T_ERR`, which looks suspicious because it likely intended `CVMX_L2D_ERR`.
  - No interrupt mode; error detection latency depends on EDAC polling cadence.
- Study notes: split logic by silicon generation first; the data/tag block index passed to EDAC (`0` vs `1`) matters for event attribution.
