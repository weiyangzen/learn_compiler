## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pow.h`
Purpose: high-level Octeon POW/Packet Order Work API plus the full ABI for POW load/store request and response formats. Important symbols: `enum cvmx_pow_tag_type`, `cvmx_pow_tag_op_t`, `cvmx_pow_tag_req_t`, `cvmx_pow_load_addr_t`, `cvmx_pow_tag_load_resp_t`, and inline APIs such as `cvmx_pow_work_request_*`, `cvmx_pow_tag_sw*`, `cvmx_pow_desched`, `cvmx_pow_work_submit`, and tag helpers (`CVMX_TAG_SW_BITS`, `cvmx_pow_tag_compose`).

Dependencies/integration: builds on `cvmx-pow-defs.h`, `cvmx-scratch.h`, `cvmx-wqe.h`, and core I/O helpers/macros from the wider CVMX layer (`cvmx_read_csr`, `cvmx_write_io`, `cvmx_send_single`, `CVMX_SYNCWS`, `CVMX_IO_SEG`, device IDs). Risks/study notes: correctness depends on subtle POW state rules; many APIs have `_nocheck` variants that assume no pending switch, NULL/NULL_NULL transitions are constrained, async work responses depend on scratchpad layout, and the bitfield unions are ABI-critical for endianness and hardware revision behavior.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-rnm-defs.h`
Purpose: register map for the RNM/random-number block. Important symbols: fixed CSR addresses (`CVMX_RNM_*`) and unions for `bist_status`, `ctl_status`, `eer_dbg`, `eer_key`, and `serial_num`, including model-specific layouts (`cn30xx`, `cn50xx`, `cn63xx`).

Dependencies/integration: relies on `CVMX_ADD_IO_SEG` from core CVMX headers and is consumed by code doing CSR reads/writes. Risks/study notes: fields change by model generation, especially `ctl_status`; code must choose the right view or it will misprogram entropy/RNG control bits.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-rst-defs.h`
Purpose: reset-controller CSR definitions for boot/reset state, delays, PCIe link reset control, interrupt state, power gating, and soft resets. Important symbols: `CVMX_RST_*` address macros and unions such as `cvmx_rst_boot`, `cvmx_rst_ctlx`, `cvmx_rst_delay`, `cvmx_rst_pp_power`, with model-specific variants like `cn70xx`.

Dependencies/integration: pure register-schema header used by reset/bring-up code; addresses are formed with `CVMX_ADD_IO_SEG`. Risks/study notes: many fields are board- or model-sensitive, and several registers control reset sequencing directly, so wrong bitfield interpretation can brick interface bring-up or power management.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-scratch.h`
Purpose: inline accessors for the per-core local scratchpad window. Important symbols: `CVMX_SCRATCH_BASE` and `cvmx_scratch_read{8,16,32,64}` / `cvmx_scratch_write{8,16,32,64}`.

Dependencies/integration: depends on `CASTPTR`; POW async APIs use this scratch space for IOBDMA responses. Risks/study notes: comments and function names show a small documentation mismatch (`write16` comment says 32-bit, `write32` comment says 16-bit); all addresses are byte addresses and callers must enforce alignment/ownership.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sli-defs.h`
Purpose: selected SLI/PCIe-side register layouts and one model-dependent address helper. Important symbols: `CVMX_SLI_PCIE_MSI_RCV_FUNC()` switches on Octeon family/pass; unions define control words like `cvmx_sli_ctl_portx`, `cvmx_sli_mem_access_ctl`, `cvmx_sli_s2m_portx_ctl`, and `cvmx_sli_mem_access_subidx`.

Dependencies/integration: uses `uapi/asm/bitfield.h`’s `__BITFIELD_FIELD` and model helpers such as `cvmx_get_octeon_family()` / `OCTEON_IS_MODEL()`. Risks/study notes: address selection differs for CN78XX pass1 versus later parts, and `subidx` has a CN68XX-specific base-address width change.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-spi.h`
Purpose: public SPI4 interface control API and callback contract. Important symbols: `cvmx_spi_mode_t`, `cvmx_spi_callbacks_t`, `cvmx_spi_is_spi_interface()`, external startup/restart/callback setter APIs, plus stubbed SPI4000 helpers that currently return zeroed/default results.

Dependencies/integration: depends on `cvmx-gmxx-defs.h` for `CVMX_GMXX_INF_MODE()` and `cvmx_gmxx_rxx_rx_inbnd`. Risks/study notes: much of the real behavior is external, so this header mainly defines sequencing hooks; `cvmx_spi_is_spi_interface()` hard-codes mode bits, and SPI4000 helpers are placeholders rather than detection logic.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-spinlock.h`
Purpose: lightweight Octeon-only spinlocks for coordination with boot monitor / non-Linux agents, not Linux spinlock-compatible. Important symbols: `cvmx_spinlock_t`, `cvmx_spinlock_lock/unlock/trylock`, and bit-lock variants operating on bit 31 of a shared word.

Dependencies/integration: uses `cvmx-asm.h` barriers and MIPS `ll/sc`, `bbit1`, `ins` inline assembly. Risks/study notes: semantics differ from kernel locking, fairness is minimal, and bit-lock unlock is non-atomic by design, assuming the rest of the word is protected by the lock.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-spxx-defs.h`
Purpose: CSR schema for the SPX/SPXX SPI4 physical/interface block. Important symbols: address macros for interrupt, clock, training, deskew, backpressure, and TPA counters; unions like `cvmx_spxx_clk_ctl`, `cvmx_spxx_int_reg`, `cvmx_spxx_dbg_deskew_ctl`, `cvmx_spxx_trn4_ctl`, plus model-specific `drv_ctl` layouts.

Dependencies/integration: consumed by SPI bring-up, interrupt, and diagnostics code; `__cvmx_interrupt_spxx_int_msk_enable()` is declared externally. Risks/study notes: many fields are link-training/deskwing knobs with hardware-specific meaning, so this header is ABI-critical but behaviorally thin.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sriox-defs.h`
Purpose: extensive register map for the SRIO controller, covering access control, message ingress/egress, maintenance transactions, interrupts, bells, credits, tagging, and status. Important symbols: large `CVMX_SRIOX_*` macro set and unions for `imsg_*`, `omsg_*`, `maint_*`, `int_*`, `rx/tx_*`, with many model-specific layouts (`cn63xx`, `cn63xxp1`).

Dependencies/integration: pure CSR ABI layer for SRIO driver/runtime code. Risks/study notes: this file is dense and revision-sensitive; interrupt/status unions expose multiple protocol-level event classes, and model-specific field widths/removed bits make blind reuse across chips unsafe.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-srxx-defs.h`
Purpose: receive-side SPI4 CSR definitions. Important symbols: `CVMX_SRXX_*` macros and unions for `com_ctl`, `ign_rx_full`, `spi4_calx`, `spi4_stat`, and software tick injection/control registers.

Dependencies/integration: used by SPI receive-path bring-up and diagnostics, paired conceptually with `cvmx-spxx-defs.h` and `cvmx-stxx-defs.h`. Risks/study notes: calendar and software tick fields are protocol-facing configuration, so parity/layout mistakes can break framing or simulation/testing flows.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-stxx-defs.h`
Purpose: transmit-side SPI4 CSR definitions. Important symbols: `CVMX_STXX_*` address macros and unions for arbitration, calendar, min burst, interrupt masks/status, SPI4 data/statistics, and transmit byte/packet counters.

Dependencies/integration: complements SRXX/SPXX definitions; external `__cvmx_interrupt_stxx_int_msk_enable()` suggests separate interrupt setup code. Risks/study notes: TX-side error bits (`diperr`, `nosync`, `frmerr`, `syncerr`) and calendar/parity fields are critical to interface stability.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sysinfo.h`
Purpose: runtime system/board information contract populated from the bootloader. Important symbols: `struct cvmx_sysinfo` with DRAM sizing, memory descriptor address, heap/stack bounds, `cvmx_coremask`, clocks, board identity, MAC pool, compact flash/LED physical addresses, and `cvmx_sysinfo_get()`.

Dependencies/integration: used widely by CVMX helpers such as timeout computations (`cpu_clock_hz`) and board/platform setup. Risks/study notes: comments explicitly distinguish physical versus virtual fields, and some fields are only minimally required when Linux/U-Boot reuse executive helpers.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-uctlx-defs.h`
Purpose: USB controller/PHY CSR definitions for the UCTL block. Important symbols: `CVMX_UCTLX_*` macros and unions for clock/reset control, EHCI/OHCI behavior, FIFO watermarks, interrupt enable/status, PHY bist, and per-port PHY tuning/control.

Dependencies/integration: register schema for USB host init code; note `block_id` is mostly ignored in address macros here. Risks/study notes: clock/reset and PHY-tuning registers are especially sensitive; misprogramming `clk_rst_ctl` or `uphy_portx_ctl_status` can prevent PHY bring-up.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-wqe.h`
Purpose: canonical Octeon work-queue entry definition, including packet metadata generated by PIP/IPD and software accessors for port/group/QoS. Important symbols: `struct cvmx_wqe`, `cvmx_pip_wqe_word2`, `union cvmx_wqe_word0/word1`, `OCT_TAG_TYPE_STRING`, and inline getters/setters that switch on `OCTEON_FEATURE_CN68XX_WQE`.

Dependencies/integration: depends on `cvmx-packet.h`; tightly coupled to POW (`cvmx-pow.h`) because WQEs are the unit of scheduling and tag/group updates. Risks/study notes: layout differs materially between CN68XX and older parts, including where port/group/QoS live; all bitfields are hardware ABI and packet-data placement assumes exact 128-byte cache-line-aligned layout.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx.h`
Purpose: central CVMX foundation header providing address-space macros, pointer/physical conversions, 64-bit MMIO accessors, CSR helpers, core/node/cycle queries, bit-manipulation helpers, and common includes. Important symbols: `CVMX_ADD_IO_SEG`, `cvmx_ptr_to_phys`, `cvmx_phys_to_ptr`, `cvmx_write_csr`, `cvmx_read_csr`, `cvmx_send_single`, `cvmx_get_core_num`, `cvmx_get_cycle`, `CVMX_WAIT_FOR_FIELD64`, and `cvmx_octeon_num_cores`.

Dependencies/integration: aggregates many Octeon block definition headers and underpins almost every other CVMX header in this subset. Risks/study notes: MMIO ordering behavior is encoded here (`cvmx_write_csr` forces an RSL readback), pointer translation differs for 32/64-bit modes and XKPHYS/kseg cases, and timeout helpers depend on valid `cvmx_sysinfo_get()->cpu_clock_hz`.

## `sources/bpf-next/arch/mips/include/asm/octeon/octeon-feature.h`
Purpose: feature-detection layer mapping chip models/fuses to logical capabilities. Important symbols: `enum octeon_feature`, `enum octeon_feature_bits`, `octeon_has_crypto()`, and `octeon_has_feature()` with model/fuse-based cases for PCIe, SRIO, USB, PKND, CN68XX WQE layout, CIU generations, FAU/FPA3, and more.

Dependencies/integration: includes MIO and RNM defs for fuse/register access and relies on `OCTEON_IS_MODEL()` plus `cvmx_read_csr()`. Risks/study notes: some features are pure model checks, others also depend on fuses (`DORM_CRYPTO`), so static assumptions can be wrong on partially disabled silicon.

## `sources/bpf-next/arch/mips/include/asm/octeon/octeon-model.h`
Purpose: chip model/revision taxonomy and runtime matching logic. Important symbols: the many `OCTEON_CN*` / `OCTEON_CNF*` constants, mask/flag macros (`OM_IGNORE_REVISION`, `OM_MATCH_*`), `OCTEON_IS_MODEL()`, family helpers (`OCTEON_IS_OCTEON{1,2,3}`), and `cvmx_get_octeon_family()`.

Dependencies/integration: depends on `cvmx_get_proc_id()` / `cvmx_read_csr()` declarations and includes `octeon-feature.h` at the end to layer features on top of model detection. Risks/study notes: matching logic is nontrivial because CN3xxx and CN5xxx+ encode revisions differently; this header is the basis for nearly all per-model branches in the Octeon code.

## `sources/bpf-next/arch/mips/include/asm/octeon/octeon.h`
Purpose: Linux-facing Octeon platform umbrella with bootmem alloc APIs, boot descriptor layout, NPI helpers, IRQ/SMP hooks, CPU BIST hooks, and assorted board/platform queries. Important symbols: `struct octeon_boot_descriptor`, `union octeon_cvmemctl`, `octeon_npi_{read32,write32}`, bootmem alloc/free prototypes, and CIU3 IRQ helper declarations.

Dependencies/integration: includes `cvmx.h` and Linux `asm/bitfield.h`; bridges generic kernel code to Octeon firmware/platform services. Risks/study notes: `octeon_boot_descriptor` is explicitly ABI-coupled to assembly and bootloader layout, with endian-specific packing and flag definitions that must not drift.

## `sources/bpf-next/arch/mips/include/asm/octeon/pci-octeon.h`
Purpose: Octeon-specific PCI/PCIe DMA and BAR layout constants plus IRQ mapping indirection. Important symbols: `CVMX_PCIE_BAR1_PHYS_BASE/SIZE`, `CVMX_PCIE_BAR1_RC_BASE`, `OCTEON_BAR2_PCI_ADDRESS`, `enum octeon_dma_bar_type`, `octeon_pcibios_map_irq`, `octeon_dma_bar_type`, and `octeon_pci_dma_init()`.

Dependencies/integration: sits between Octeon PCI host support and generic PCI/DMA code. Risks/study notes: BAR/DMA mapping type determines address translation semantics, so platform code must select the right `octeon_dma_bar_type` for PCI vs PCIe generation.

## `sources/bpf-next/arch/mips/include/asm/paccess.h`
Purpose: protected memory/device access wrappers that catch instruction/data bus errors and convert them to `-EFAULT`. Important symbols: `get_dbe`, `put_dbe`, the `__get_dbe_*`/`__put_dbe_*` inline-asm machinery, exception handlers `handle_ibe`/`handle_dbe`, and `search_dbe_table()`.

Dependencies/integration: depends on `linux/errno.h`, build-time 32/64-bit choice of `__PA_ADDR`, and MIPS exception table sections (`__dbe_table`, `.fixup`). Risks/study notes: only sizes 1/2/4/8 are supported, behavior relies on toolchain/assembler section semantics, and these helpers are for potentially faulting MMIO/memory paths.

## `sources/bpf-next/arch/mips/include/asm/page.h`
Purpose: MIPS page/MMU primitives: physical/virtual translation, page type wrappers, huge-page sizing, alias handling, and page-copy helpers. Important symbols: `page_size_ftlb()`, `HPAGE_*`, `ARCH_PFN_OFFSET`, `clear_user_page`, `pte_t/pgd_t/pgprot_t`, `__pa`, `__va`, `virt_to_pfn`, `virt_addr_valid`, and `kaslr_offset()`.

Dependencies/integration: pulls in MIPS register/space headers, VDSO page definitions, generic memory model helpers, and uses architecture hooks like `flush_data_cache_page`. Risks/study notes: address translation changes with 32/64-bit mode and EVA, huge-page macros are compile-time gated, and alias detection affects cache maintenance correctness.

## `sources/bpf-next/arch/mips/include/asm/pci.h`
Purpose: MIPS PCI architecture interface between board code and common PCI code. Important symbols: `struct pci_controller`, `register_pci_controller()`, `pcibios_map_irq`, `pcibios_plat_dev_init`, `pci_load_of_ranges`, domain helpers (`pci_proc_domain`, `set_pci_need_domain_info`), and minimum IO/MEM constants.

Dependencies/integration: ties device tree, IO resources, PCI ops, and domain numbering into the common PCI subsystem; conditionalized heavily by `CONFIG_PCI_DRIVERS_LEGACY`, `CONFIG_OF`, and domain configs. Risks/study notes: board code is expected to populate controller resources and bus-number methods correctly, and domain behavior differs depending on legacy vs generic PCI domain support.
