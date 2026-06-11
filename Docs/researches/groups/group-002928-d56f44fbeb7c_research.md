## `sources/bpf-next/drivers/ntb/hw/idt/ntb_hw_idt.c`
Implements the full IDT PCIe switch NTB driver: PCI probe/remove, MMIO/global-register access, NTB link management, memory windows, doorbells, messages, hwmon temperature exposure, IRQ handling, and DebugFS introspection.

- Core register access is split between local config-space helpers `idt_nt_read`/`idt_nt_write` and global-space helpers `idt_sw_read`/`idt_sw_write`; global access serializes through `gasa_lock` because the switch exposes a shared address/data window (`IDT_NT_GASAADDR`/`IDT_NT_GASADATA`).
- Static tables `ntdata_tbl`, `portdata_tbl`, and `partdata_tbl` are the driver’s hardware map abstraction; most runtime logic indexes through these instead of hardcoding register offsets.
- NTB topology discovery is done by `idt_scan_ports`, which reads local port/partition from capability and global status registers, then builds `peers[]`, `port_idx_map[]`, and `part_idx_map[]`.
- Link bring-up/teardown uses `idt_ntb_local_link_enable`/`idt_ntb_local_link_disable`: enable completion translation, populate/clear NT mapping table entries, and signal peers via global-signal status. `idt_ntb_link_is_up` combines local and per-peer checks.
- Memory-window support is configuration-driven rather than negotiated: `idt_scan_mws` walks BAR setup registers, infers direct vs LUT windows, and computes alignments/sizes. Translation programming is split between direct BAR programming and LUT entry programming in `idt_ntb_peer_mw_set_trans`.
- Doorbells and messages map onto the Linux NTB API with one shared interrupt source. `idt_db_isr` and `idt_msg_isr` only notify NTB core; status/clear semantics remain register-driven and partly level-trigger-like.
- Temperature support is exposed through hwmon sysfs attributes (`temp1_input`, history, offset, reset). Conversion helpers encode/decode the device’s 0:7:1 temperature format.
- IRQ setup allocates a single vector and installs only a threaded handler `idt_thread_isr`; it dispatches on `IDT_NT_NTINTSTS` bits to message/doorbell/switch-event handlers.
- Integration role: registers `idt_ntb_ops` with the NTB core, binds via `pci_driver`, optionally creates a per-device DebugFS info file, and registers hwmon on the same PCI function.
- Risks: `idt_pci_probe` discards the return value of `idt_scan_ports`, so “no active peer found” does not abort probe; later subsystems may run with an unusable peer topology. Shared-register programming relies on correct lock discipline; the comments warn against concurrent plain writes around read-modify-write helpers. DebugFS message reporting falls back invalid source partitions to peer index 0, which can hide routing/configuration issues.
- Study notes: read this file alongside the header macros/tables first; the runtime logic is mostly “decode header constants, then program register blocks under small spinlocks.”

## `sources/bpf-next/drivers/ntb/hw/idt/ntb_hw_idt.h`
Defines the IDT NTB hardware ABI for the driver: PCI IDs, register offsets, bitfield constants, helper macros, topology/resource limits, and all private driver data structures.

- `IDT_PCI_DEVICE_IDS` builds `struct pci_device_id` entries with class filtering and embeds per-model configuration through `driver_data`.
- The header is register-heavy: NT local config-space offsets (`IDT_NT_*`) and switch-global offsets (`IDT_SW_*`) cover ports, partitions, messages, doorbells, switch events, BAR setup, LUT, mapping table, and temperature sensor blocks.
- Bitfield helpers `GET_FIELD`, `SET_FIELD`, and `IS_FLD_SET` are central to the implementation; most of the `.c` file manipulates registers through these macros.
- Resource/configuration constants matter to semantics: `IDT_MSG_CNT=4`, `IDT_BAR_CNT=6`, `IDT_MAX_NR_MWS=29`, `IDT_TRANS_ALIGN=4`, `IDT_DIR_SIZE_ALIGN=1`, and temperature bounds/format expectations.
- Private structures encode the driver model: `idt_mw_cfg` describes inferred memory-window capabilities; `idt_ntb_peer` stores discovered remote ports; `idt_ntb_dev` aggregates NTB core state, peer maps, locks, MMIO base, hwmon mutex, and DebugFS node.
- Table descriptor structs `idt_ntb_bar`, `idt_ntb_msg`, `idt_ntb_regs`, `idt_ntb_port`, and `idt_ntb_part` are the data-model backing for the static tables in `ntb_hw_idt.c`.
- Dependencies/integration: pulls in Linux PCI/NTB/interrupt/spinlock/mutex types and exposes `to_ndev_ntb` for NTB core callback implementations.
- Risks: `struct idt_89hpes_cfg` uses a flexible array member and driver_data pointer casting, so correctness depends on all static instances being laid out exactly as expected. `port_idx_map`/`part_idx_map` are `char`, so sentinel use with `-EINVAL` relies on truncation conventions.
- Study notes: this header is the authoritative hardware map; understanding the driver mostly means understanding how these offsets and masks are grouped.

## `sources/bpf-next/drivers/ntb/hw/intel/Kconfig`
Build-time configuration entry for the Intel NTB driver.

- Defines `CONFIG_NTB_INTEL` as a tristate.
- Restricts availability to `X86_64`, reflecting Intel server/SoC hardware support expectations in this driver family.
- Integration role: gates compilation of `ntb_hw_intel.o` and its generation-specific subobjects through the directory `Makefile`.
- Risk/study note: no extra dependencies are declared here beyond architecture, so runtime/probe-time device filtering is handled entirely in the driver code.

## `sources/bpf-next/drivers/ntb/hw/intel/Makefile`
Kbuild wiring for the Intel NTB driver.

- Builds composite object `ntb_hw_intel.o` when `CONFIG_NTB_INTEL` is enabled.
- Statically links three generation-specific translation units: `ntb_hw_gen1.o`, `ntb_hw_gen3.o`, and `ntb_hw_gen4.o`.
- Integration role: the shared probe/dispatch layer lives in `ntb_hw_gen1.c`, while Gen3/Gen4 specializations contribute ops and init paths through the same module.
- Study note: this file shows that “gen1” source is also the common module entry point, not just legacy hardware support.

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen1.c`
Primary Intel NTB driver implementation and common control path for Gen1, with shared abstractions reused by Gen3/Gen4.

- Exposes module parameters for B2B memory-window selection/sharing and explicit Xeon B2B translated addresses; these are important runtime knobs for broken/default hardware configurations.
- The `intel_ntb_dev` abstraction is driven through per-generation register vtables: `intel_ntb_reg`, `intel_ntb_alt_reg`, and `intel_ntb_xlat_reg`. Common helpers such as `ndev_db_read`, `ndev_db_write`, `ndev_spad_read`, `ndev_init_isr`, and `intel_ntb_mw_get_align` operate through these tables.
- Unsafe-hardware handling is explicit. `ndev_reset_unsafe_flags`, `ndev_is_unsafe`, and `ndev_ignore_unsafe` propagate hardware errata into NTB API behavior, especially for doorbells and scratchpads.
- Interrupt setup attempts MSI-X first, then MSI, then shared INTx. Vector grouping is abstracted by `ndev_vec_mask`, `db_vec_shift`, and `db_link_mask`.
- DebugFS support (`ndev_ntb_debugfs_read`) dumps topology, B2B layout, link status, MW sizing, doorbell state, translation registers, and some hardware error registers. `ndev_debugfs_read` dispatches to Gen1/Gen3/Gen4-specific readers.
- Common NTB API callbacks cover memory windows, link control, doorbells, scratchpads, peer addressing, and registration. `intel_ntb_ops` is the Gen1/default ops table.
- Gen1/Xeon-specific logic includes `xeon_poll_link`, `xeon_ppd_topo`, `xeon_setup_b2b_mw`, `xeon_init_ntb`, and `xeon_init_dev`. These functions decode the PPD topology bits, configure split BAR behavior, handle multiple errata classes, and set up B2B register reachability.
- Probe path `intel_ntb_pci_probe` allocates `intel_ntb_dev`, dispatches by detected generation, initializes PCI/MMIO, generation-specific device state, resets unsafe flags, primes link state, creates DebugFS, and registers with the NTB core.
- Dependencies/integration: relies on the NTB subsystem, Linux PCI/IRQ APIs, and generation-specific ops exported by `ntb_hw_gen3.c` and `ntb_hw_gen4.c`.
- Risks: error-handling spans shared and generation-specific init, so ordering is delicate. The B2B path mutates `mw_count` and overlays peer register access through a selected MW, which is easy to misread. Some behavior is intentionally parameter-driven because hardware defaults are unreliable.
- Study notes: treat this file as both “Gen1 support” and “common Intel NTB framework.” Follow the vtable fields from `intel_ntb_dev` to understand how newer generations reuse the same API surface.

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen1.h`
Gen1/Xeon register map, errata flags, constants, and shared function declarations for the Intel NTB driver stack.

- Defines all key Gen1 MMIO/config offsets: translation bases/limits, secondary BARs, PPD/topology byte, doorbells, scratchpads, error/status registers, and B2B-specific windows.
- Encodes Gen1 topology interpretation via `XEON_PPD_*` masks and values for PRI/SEC/B2B USD/DSD modes plus split-BAR detection.
- Resource shape constants matter: `XEON_MW_COUNT=2`, `HSX_SPLIT_BAR_MW_COUNT=3`, `XEON_DB_COUNT=15`, `XEON_DB_MSIX_VECTOR_COUNT=4`, `XEON_SPAD_COUNT=16`, and the fixed B2B peer-config window size `XEON_B2B_MIN_SIZE=0x8000`.
- Errata flags declared here (`NTB_HWERR_SDOORBELL_LOCKUP`, `NTB_HWERR_SB01BASE_LOCKUP`, `NTB_HWERR_B2BDOORBELL_BIT14`, `NTB_HWERR_MSIX_VECTOR32_BAD`, `NTB_HWERR_BAR_ALIGN`, `NTB_HWERR_LTR_BAD`) drive runtime workarounds across all Intel generations.
- Declares shared helpers and NTB callbacks implemented mostly in `ntb_hw_gen1.c`, including interrupt setup, MW mapping helpers, DB/SPAD accessors, and link functions.
- Integration role: this header is the bridge between the common Intel core and generation-specific files; both Gen3 and Gen4 include it for reused errata constants and helper prototypes.
- Study note: despite the name, the errata namespace extends beyond Gen1 and is reused for later-generation quirks.

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen3.c`
Adds Skylake/Gen3-specific register layout, B2B setup, interrupt-vector remapping, and NTB ops overrides on top of the shared Intel NTB framework.

- `gen3_reg`, `gen3_pri_reg`, `gen3_b2b_reg`, and `gen3_sec_xlat` provide the Gen3 vtable/register description consumed by common helpers from `ntb_hw_gen1.c`.
- `gen3_poll_link` clears the link-status interrupt through the doorbell-clear register and refreshes cached `lnk_sta` from PCI config space.
- `gen3_init_isr` reprograms interrupt-vector routing because hardware comes up with vectors shifted (`1-32,0`); this aligns doorbell bits and MSI-X vectors before delegating to shared `ndev_init_isr`.
- `gen3_init_ntb` supports only B2B topologies in this visible code. It sets MW/SPAD/DB counts, handles the vector-32 hardware quirk, configures zero-length incoming windows for B2B setup, and enables secondary-side memory/mastering.
- `gen3_init_dev` reads the legacy PPD byte via `XEON_PPD_OFFSET`, derives topology with the shared `xeon_ppd_topo`, forces `NTB_HWERR_MSIX_VECTOR32_BAD`, and then initializes hardware plus interrupts.
- Gen3 overrides several NTB API semantics: `intel_ntb3_mw_set_trans` programs paired local/endpoint limits, `intel_ntb3_peer_db_addr` exposes per-bit DB addresses, `intel_ntb3_peer_db_set` uses per-bit writes, and `intel_ntb3_db_read`/`intel_ntb3_db_clear` operate on the interrupt-status/clear register rather than the bell register.
- `ndev_ntb3_debugfs_read` prints Gen3-specific translation and error registers.
- Dependencies/integration: uses common Intel abstractions from `ntb_hw_intel.h` and helper functions/errata definitions from `ntb_hw_gen1.h`.
- Risks: only B2B topology is handled here; non-B2B Gen3 devices would reject probe based on visible code. The explicit vector remap and DB link-mask workaround are hardware-specific and easy to break if register counts change.
- Study notes: compare this file directly against Gen1 to see what truly changed between generations: mostly DB semantics, translation-register layout, and IRQ routing.

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen3.h`
Gen3 register definitions, constants, inline doorbell accessors, and exported Gen3-specific function prototypes.

- Maps Gen3 config/MMIO offsets for inbound/outbound translation windows, interrupt status/mask, scratchpads, doorbells, and peer-visible BAR bases.
- Defines Gen3 resource counts and IRQ geometry: `GEN3_DB_COUNT=32`, link bit at 32, `GEN3_DB_MSIX_VECTOR_COUNT=33`, shift `1`, total shift `33`, and `GEN3_SPAD_COUNT=16`.
- `gen3_db_ioread`/`gen3_db_iowrite` switch doorbell access to 64-bit MMIO, unlike Gen1’s 16-bit accessors.
- Exposes the Gen3 ops table `intel_ntb3_ops` and helper entry points such as `gen3_init_dev`, `intel_ntb3_link_enable`, and Gen3-specific DB operations.
- Integration role: parameterizes the common Intel core for Skylake-class B2B-only hardware.
- Study note: this header is small but important because it marks the semantic jump from legacy doorbell registers to indexed doorbell windows.

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen4.c`
Implements Gen4/Gen5/Gen6 Intel NTB specialization, mainly for ICX/SPR-style B2B hardware with MMIO-resident link control/status and newer translation rules.

- `gen4_reg`, `gen4_pri_reg`, `gen4_b2b_reg`, and `gen4_sec_xlat` define the register model used by the shared Intel NTB core.
- `get_ppd0` abstracts the training-control register offset difference between Gen4/Gen5 and Gen6.
- `gen4_poll_link` must first acknowledge `DLLSCS` in `GEN4_SLOTSTS` before clearing the link interrupt bit, then refreshes cached `lnk_sta` from MMIO rather than PCI config space.
- `gen4_init_ntb` hardcodes B2B assumptions in visible code: it sets counts, chooses pri/b2b register blocks, calls `gen4_setup_b2b_mw`, and unmasks valid doorbells.
- Topology decode is split between `gen4_ppd_topo` and `spr_ppd_topo` because SPR/GNR/DMR use different PPD bit encodings.
- `gen4_init_dev` sets generation-specific errata flags (`NTB_HWERR_BAR_ALIGN`, `NTB_HWERR_LTR_BAD` on ICX), reads PPD1 from MMIO, initializes NTB state, and forces initial link-disable in `GEN4_LINK_CTRL_OFFSET`.
- `intel_ntb4_mw_set_trans` adds `bar2_idx` programming for BAR-alignment-constrained hardware; when alignment errata do not apply, address alignment relaxes to `PAGE_SIZE`.
- `intel_ntb4_link_enable`/`intel_ntb4_link_disable` manage LTR programming, snoop bits, link-disable state, and explicit start of link training through PPD0.
- `intel_ntb4_mw_get_align` exposes generation-specific alignment rules to the NTB API.
- `intel_ntb4_ops` largely reuses Gen3 DB operations and common SPAD/MW helpers, showing strong continuity across later generations.
- Risks: topology support is narrower than the generic NTB API surface suggests; visible code handles B2B only. Link bring-up depends on PPD link-training state and LTR programming, so ordering matters. ICX errata alter both alignment and LTR behavior.
- Study notes: this file is best read as “Gen3 semantics plus MMIO link control and stricter hardware quirks,” not a full architectural rewrite.

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen4.h`
Gen4/Gen5/Gen6 register/bitfield definitions and light helper logic for newer Intel NTB hardware.

- Declares MMIO/config offsets for translation windows, doorbells, scratchpads, LTR control, link control/status, PPD registers, and slot status.
- Encodes two different topology bit schemes: `GEN4_PPD_*` for ICX-style parts and `SPR_PPD_*` for SPR/GNR/DMR-style parts.
- Defines Gen4 resource geometry matching Gen3 in size but not in register placement: 32 doorbells plus one link bit, 33 MSI-X vectors, 16 scratchpads.
- Contains control-bit definitions used during link enable/disable and LTR setup: `NTB_CTL_E2I_*`, `NTB_CTL_I2E_*`, `NTB_LTR_*`, `GEN4_LINK_CTRL_LINK_DISABLE`, and `GEN4_SLOTSTS_DLLSCS`.
- Exports `gen4_init_dev`, `ndev_ntb4_debugfs_read`, and `intel_ntb4_ops`.
- Inline helpers `pdev_is_ICX` and `pdev_is_SPR` classify Gen4-family devices by PCI revision, which feeds errata selection in `ntb_hw_gen4.c`.
- Risk/study note: the header duplicates the `ndev_ntb4_debugfs_read` declaration; harmless in C but a small cleanliness issue.

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_intel.h`
Shared Intel NTB internal interface header: device IDs, control/status bit definitions, common structs, and generation-detection helpers.

- Enumerates all supported Intel NTB PCI device IDs from legacy JSF/SNB/IVT/HSX/BDX through SKX, ICX, GNR, and DMR.
- Defines generic NTB control bits (`NTB_CTL_*`), link-status decoding macros (`NTB_LNK_STA_*`), unsafe API flags, and BAR masks used across generations.
- Key abstraction structs are here: `intel_ntb_reg` for per-generation behavior, `intel_ntb_alt_reg` for self/peer register block offsets, `intel_ntb_xlat_reg` for translation-register layout, `intel_b2b_addr` for fixed B2B addresses, `intel_ntb_vec` for IRQ bookkeeping, and `intel_ntb_dev` for the full driver instance.
- `intel_ntb_dev` is the main state hub: NTB core object, B2B overlay configuration, cached link/db state, spinlock-protected mask cache, interrupt allocations, register vtables, MMIO pointers, errata flags, DebugFS nodes, and Gen4 `dev_up` state.
- Inline `pdev_is_gen1`/`pdev_is_gen3`/`pdev_is_gen4`/`pdev_is_gen5`/`pdev_is_gen6` select the generation-specific init path in probe.
- Integration role: every Intel source file depends on this header; it is the common contract that lets `ntb_hw_gen1.c` host the module entry while later-generation files plug into it.
- Study note: this is the best starting point for the Intel subset because it defines both the runtime object model and the generation split.

## `sources/bpf-next/drivers/ntb/hw/mscc/Kconfig`
Build-time configuration entry for the MicroSemi Switchtec NTB driver.

- Defines `CONFIG_NTB_SWITCHTEC` as a tristate.
- Uses `select PCI_SW_SWITCHTEC`, indicating this NTB support shares the hardware interface with the Switchtec management driver and depends on that support being built.
- Integration role: enables `ntb_hw_switchtec.o` through the local `Makefile`.
- Study note: unlike the Intel Kconfig, this one declares a functional dependency via `select`, not just architecture gating.

## `sources/bpf-next/drivers/ntb/hw/mscc/Makefile`
Kbuild entry for the MicroSemi Switchtec NTB driver.

- Builds `ntb_hw_switchtec.o` when `CONFIG_NTB_SWITCHTEC` is enabled.
- Integration role: minimal one-object module wiring; actual implementation is outside the provided subset.
- Study note: no composite subobjects are listed here, so the Switchtec driver is packaged as a single translation unit in this tree view.
