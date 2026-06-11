## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pemx-defs.h`
- Purpose: low-level CSR address map and typed 64-bit register layouts for `PEMX`, the Octeon PCIe block handling BAR windows, config cycles, interrupt state, credits, and debug/diagnostic status.
- Important symbols: `CVMX_PEMX_*` macros compute MMIO addresses from `block_id`/`offset`; unions such as `cvmx_pemx_bar_ctl`, `cvmx_pemx_ctl_status`, `cvmx_pemx_dbg_info`, `cvmx_pemx_int_*`, and `cvmx_pemx_tlp_credits` expose field-level programming.
- Dependencies/integration: depends on `CVMX_ADD_IO_SEG`, `uint64_t`, and `__BIG_ENDIAN_BITFIELD`; intended to be consumed by higher-level PCIe/SoC code that reads and writes these CSRs directly.
- Risks/study notes: address formulas silently mask `block_id` to 1 and small `offset` widths, so invalid callers alias valid registers; bitfield ABI is endianness-sensitive; several layouts have chip-specific overlays (`cn61xx`), so readers must match the union view to the active SoC revision.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pescx-defs.h`
- Purpose: analogous CSR/bitfield header for `PESCX`, another Octeon PCIe controller block, covering BIST, cfg read/write, BAR translations, debug, diagnostics, control, and credit accounting.
- Important symbols: `CVMX_PESCX_*` address macros plus unions like `cvmx_pescx_ctl_status`, `cvmx_pescx_ctl_status2`, `cvmx_pescx_bist_status*`, `cvmx_pescx_dbg_info*`, and `cvmx_pescx_tlp_credits`; this header exposes more explicit revision overlays than `pemx`.
- Dependencies/integration: same core dependencies as other Cavium CSR headers; likely used by PCIe bring-up and interrupt/error handling paths that need exact register packing for multiple silicon generations.
- Risks/study notes: chip-specific variants (`cn52xxp1`, `cn56xx`, `cn52xx`) materially change field widths and even available bits; `cvmx_pescx_tlp_credits.s` is entirely reserved while revision-specific views carry meaning, so generic callers cannot assume the default struct is useful.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pexp-defs.h`
- Purpose: pure register-address catalog for the broader PCIe/NPEI/SLI complex, including DMA engines, MSI routing, packet input/output paths, debug state, and window control.
- Important symbols: large `CVMX_PEXP_NPEI_*` and `CVMX_PEXP_SLI_*` macro families cover queue state, packet engines, MSI receive/enable maps, DMA doorbells/counts, and memory-window programming.
- Dependencies/integration: depends on `CVMX_ADD_IO_SEG`; unlike the other headers, it provides addresses only, so typed bitfields must live elsewhere or be handled manually by callers.
- Risks/study notes: some formulas use masked offsets and non-obvious address arithmetic such as `... + ((offset) & 31) * 16 - 16*12`; NPEI and SLI expose parallel register families, so code must select the correct namespace rather than assuming one universal PCIe backend.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pip-defs.h`
- Purpose: primary CSR ABI for the Packet Input Processor (PIP), spanning parse modes, per-port configuration, QoS/tagging tables, alternate skip logic, error/status interrupts, and extensive traffic statistics.
- Important symbols: `enum cvmx_pip_port_parse_mode`; `CVMX_PIP_PRT_CFGX`, `CVMX_PIP_PRT_TAGX`, `CVMX_PIP_PRT_CFGBX`, `CVMX_PIP_QOS_*`, `CVMX_PIP_TAG_*`, `CVMX_PIP_STAT*`; unions for port config/tagging, global control, watchers, stats, and special selectors like `bsel_*`.
- Dependencies/integration: depends on MMIO helpers and compile-time endianness; this is the typed register substrate consumed directly by `cvmx-pip.h` inline helpers and likely by ingress/network bring-up code.
- Risks/study notes: many unions have per-model layouts (`cn30xx` through `cn68xxp1`), so field availability changes across chips; statistics exist in multiple address families (`STAT*_PRTX`, `STAT*_X`, `XSTAT*`, `*_PKNDX`), which suggests different counting scopes that callers must not conflate.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pip.h`
- Purpose: higher-level PIP programming interface layered over `cvmx-pip-defs.h`, with enums for parse/receive/IP/L4 errors, port status structures, custom packet instruction header format, and inline configuration/status helpers.
- Important symbols: `cvmx_pip_l4_err_t`, `cvmx_pip_ip_exc_t`, `cvmx_pip_rcv_err_t`, `cvmx_pip_port_status_t`, `cvmx_pip_pkt_inst_hdr_t`; helpers `cvmx_pip_config_port`, `cvmx_pip_config_vlan_qos`, `cvmx_pip_config_diffserv_qos`, `cvmx_pip_get_port_status`, `cvmx_pip_config_crc`, `cvmx_pip_tag_mask_clear/set`.
- Dependencies/integration: includes `cvmx-wqe.h`, `cvmx-fpa.h`, and `cvmx-pip-defs.h`; relies on `cvmx_read_csr`, `cvmx_write_csr`, `cvmx_octeon_is_pass1`, and `OCTEON_IS_MODEL`, so this is a thin convenience layer over the raw CSR ABI.
- Risks/study notes: `cvmx_pip_get_port_status()` flips global `STAT_CTL.rdclr` before multi-register reads, so concurrent readers can observe destructive behavior; pass1 drop counters are corrected with a software kludge; CRC programming is gated to `CN38XX/CN58XX`; the watcher helper is explicitly deprecated and compiled out with `#if 0`.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pko-defs.h`
- Purpose: low-level CSR definitions for Packet Output (PKO), including queue/port mapping memories, doorbell/debug state, engine inflight/storage counters, CRC support, loopback settings, throttling, and rate limiting.
- Important symbols: `CVMX_PKO_MEM_*` and `CVMX_PKO_REG_*` macros; unions such as `cvmx_pko_mem_queue_ptrs`, `cvmx_pko_mem_port_rate*`, `cvmx_pko_reg_flags`, `cvmx_pko_reg_error`, `cvmx_pko_reg_engine_*`, and `cvmx_pko_reg_loopback_*`.
- Dependencies/integration: same Cavium CSR infrastructure as the other `*-defs.h` files; this header is the typed hardware contract consumed by `cvmx-pko.h` and any lower-level PKO implementation.
- Risks/study notes: debug registers are heavily overloaded by chip family, often with unrelated meanings in the same register number; queue/port/rate fields vary in width across models, so generic code must branch on model before choosing a union view.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pko.h`
- Purpose: public PKO interface for packet transmission, queue mapping, locking policy, command formatting, and port status retrieval.
- Important symbols: constants like `CVMX_PKO_MAX_OUTPUT_QUEUES`, `CVMX_PKO_NUM_OUTPUT_PORTS`, `CVMX_PKO_ILLEGAL_QUEUE`; enums `cvmx_pko_status_t` and `cvmx_pko_lock_t`; `cvmx_pko_doorbell_address_t`; `union cvmx_pko_command_word0`; inline helpers `cvmx_pko_doorbell`, `cvmx_pko_send_packet_prepare`, `cvmx_pko_send_packet_finish`, `cvmx_pko_send_packet_finish3`, `cvmx_pko_get_base_queue*`, `cvmx_pko_get_port_status`.
- Dependencies/integration: includes `cvmx-fpa.h`, `cvmx-pow.h`, `cvmx-cmd-queue.h`, and `cvmx-pko-defs.h`; integrates PKO with POW atomic tags and the shared command queue subsystem rather than writing packet commands directly to hardware.
- Risks/study notes: atomic-tag locking preserves ordering but explicitly forbids deschedule and uses a fake WQE pointer; command-queue locking is portable but does not preserve ordering; base-queue math depends on external queue-count macros; the little-endian layout of `cvmx_pko_doorbell_address_t` does not mirror the big-endian `port` width, which is worth auditing if little-endian builds matter.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pow-defs.h`
- Purpose: CSR and bitfield definitions for POW/SSO work scheduling hardware, covering BIST/ECC, QoS thresholds, per-PP group masks, work-queue interrupts, and scheduler counters/program counters.
- Important symbols: `CVMX_POW_*` plus newer `CVMX_SSO_*` macros; unions for `pow_ecc_err`, `pow_pp_grp_mskx`, `pow_qos_thrx`, `pow_wq_int*`, `pow_iq_*`, and `sso_wq_int_thrx`.
- Dependencies/integration: depends on the standard Cavium MMIO and endianness machinery; used indirectly by higher-level POW APIs and directly by code that configures scheduling groups, interrupts, or hardware thresholds.
- Risks/study notes: field widths scale with processor generation (`cn30xx` to `cn66xx`), especially for counters and thresholds; the coexistence of legacy POW and newer SSO register namespaces suggests mixed-generation support in one header, so callers must know which hardware block is actually present.
