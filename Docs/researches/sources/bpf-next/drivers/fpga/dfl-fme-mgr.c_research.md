# Research: sources/bpf-next/drivers/fpga/dfl-fme-mgr.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-mgr.c`
- Purpose: FPGA manager implementation for FME partial reconfiguration hardware.
- Important symbols: PR register block (`FME_PR_CTRL/STS/DATA/ERR/INTFC_ID_*`); manager ops `fme_mgr_write_init()`, `fme_mgr_write()`, `fme_mgr_write_complete()`, and `fme_mgr_status()`.
- Dependencies/config: supports only `FPGA_MGR_PARTIAL_RECONFIG`; `write_init` resets the PR engine, waits for idle, clears prior errors, and sets `region_id`; `write` consumes 32-bit words while polling PR credit; probe records manager compatibility ID from interface ID registers.
- Integration role: child device created by FME PR management; registered with `devm_fpga_mgr_register_full()`.
- Risks/study notes: bitstream size must be 4-byte aligned at write time or the driver errors out; status is sticky through `priv->pr_error`, so manager status reports the last PR failure until replaced.
