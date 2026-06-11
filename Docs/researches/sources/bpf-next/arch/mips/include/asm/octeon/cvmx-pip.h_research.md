# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pip.h

Source group: `group-000780-0acb72838e68`
Grouped report: `Docs/researches/groups/group-000780-0acb72838e68_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pip.h`
- Purpose: higher-level PIP programming interface layered over `cvmx-pip-defs.h`, with enums for parse/receive/IP/L4 errors, port status structures, custom packet instruction header format, and inline configuration/status helpers.
- Important symbols: `cvmx_pip_l4_err_t`, `cvmx_pip_ip_exc_t`, `cvmx_pip_rcv_err_t`, `cvmx_pip_port_status_t`, `cvmx_pip_pkt_inst_hdr_t`; helpers `cvmx_pip_config_port`, `cvmx_pip_config_vlan_qos`, `cvmx_pip_config_diffserv_qos`, `cvmx_pip_get_port_status`, `cvmx_pip_config_crc`, `cvmx_pip_tag_mask_clear/set`.
- Dependencies/integration: includes `cvmx-wqe.h`, `cvmx-fpa.h`, and `cvmx-pip-defs.h`; relies on `cvmx_read_csr`, `cvmx_write_csr`, `cvmx_octeon_is_pass1`, and `OCTEON_IS_MODEL`, so this is a thin convenience layer over the raw CSR ABI.
- Risks/study notes: `cvmx_pip_get_port_status()` flips global `STAT_CTL.rdclr` before multi-register reads, so concurrent readers can observe destructive behavior; pass1 drop counters are corrected with a software kludge; CRC programming is gated to `CN38XX/CN58XX`; the watcher helper is explicitly deprecated and compiled out with `#if 0`.
