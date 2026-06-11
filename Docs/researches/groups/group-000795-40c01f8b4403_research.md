## `sources/bpf-next/arch/mips/net/bpf_jit_comp32.c`
- Purpose: 32-bit MIPS eBPF JIT backend. It lowers eBPF ALU/load/store/jump/call/tail-call/atomic instructions into MIPS32 code and builds ABI-correct prologue/epilogue.
- Key symbols/config: `bpf2mips32` maps 64-bit eBPF regs onto MIPS register pairs with endianness-aware `lo()/hi()`. ABI constraints are encoded in `JIT_RESERVED_STACK`, `MIPS_STACK_ALIGNMENT`, `JIT_TCALL_SKIP`, caller/callee register masks, and `JIT_REG_TMP`.
- Dependencies/integration: relies heavily on helpers/macros from `"bpf_jit_comp.h"` (`emit_*`, `push_regs`, `pop_regs`, jump setup/finalization, resource tracking) plus kernel helpers such as `div64_u64`, `atomic_*`, `atomic64_*`, `bpf_jit_get_func_addr`. `build_insn()` is the dispatch point used by the common JIT pipeline.
- Risks/study notes: lots of ISA/ABI corner handling: load delay slots, big-endian return register fixups, verifier-dependent zero-extension, software fallbacks for 64-bit div/mod and atomics, and long-jump handling. Tail-call correctness depends on prologue skip bytes matching emitted entry code exactly.

## `sources/bpf-next/arch/mips/net/bpf_jit_comp64.c`
- Purpose: 64-bit MIPS eBPF JIT backend. Similar role to the 32-bit file, but uses native 64-bit registers/instructions and a simpler register map.
- Key symbols/config: `bpf2mips64` maps each eBPF register to one MIPS64 register; extra pseudo-registers `JIT_REG_TC` and `JIT_REG_ZX` carry tail-call count and a zero-extension mask. `emit_sext`, `emit_zext`, and `emit_zext_ver` are central because 32-bit ops on MIPS64 sign-extend by default.
- Dependencies/integration: also plugs into `"bpf_jit_comp.h"` and common JIT passes. Uses MIPS64 ISA feature checks (`cpu_has_mips64r2/r6`) to choose instruction forms, plus LL/SC loops for 64-bit atomics and common helpers like `emit_jmp_*`, `emit_atomic_r`, `emit_cmpxchg_r`.
- Risks/study notes: correctness hinges on explicit sign/zero-extension around 32-bit ALU/JMP paths, reinitializing the ZX mask after helper calls, and preserving tail-call count in a caller-saved register when accessed. `JALR_MASK` truncation in `emit_call()` is an ABI/codegen detail worth tracing in the shared header.

## `sources/bpf-next/arch/mips/pci/Makefile`
- Purpose: build manifest for MIPS PCI support sources.
- Key symbols/config: core objects are always `pci.o`; platform/bridge support is selected by `CONFIG_*` flags such as `CONFIG_MIPS_BONITO64`, `CONFIG_BCM63XX`, `CONFIG_CAVIUM_OCTEON_SOC`, `CONFIG_PCI_MSI`.
- Dependencies/integration: binds fixup files, host-controller `ops-*` files, and platform drivers into the MIPS PCI subsystem. MSI support for Octeon is gated separately under `CONFIG_PCI_MSI`.
- Risks/study notes: this file is the quickest way to map board/Kconfig names to implementation files; several legacy platforms mix fixups and controller ops in non-obvious pairs.

## `sources/bpf-next/arch/mips/pci/fixup-ath79.c`
- Purpose: minimal ATH79 PCI platform hooks.
- Key symbols/config: `pcibios_map_irq()` delegates to `of_irq_parse_and_map_pci`; `pcibios_plat_dev_init()` is a no-op.
- Dependencies/integration: depends on DT/OF PCI IRQ descriptions via `<linux/of_pci.h>`. Used when generic PCI enumeration needs platform IRQ assignment.
- Risks/study notes: no local validation or quirks; correctness is entirely DT-driven.

## `sources/bpf-next/arch/mips/pci/fixup-bcm63xx.c`
- Purpose: BCM63xx PCI IRQ mapping hooks.
- Key symbols/config: `pcibios_map_irq()` always returns `bcm63xx_get_irq_number(IRQ_PCI)`; `pcibios_plat_dev_init()` is a no-op.
- Dependencies/integration: ties generic PCI discovery to BCM63xx CPU interrupt numbering from `<bcm63xx_cpu.h>`.
- Risks/study notes: single shared IRQ model; no slot/pin differentiation.

## `sources/bpf-next/arch/mips/pci/fixup-cobalt.c`
- Purpose: Cobalt Qube/Raq board-specific PCI fixups, IRQ routing, and chipset quirks.
- Key symbols/config: early/header fixups adjust GT64111 class code, latency/cache settings, retry timeout registers, VIA IDE config, and board-ID extraction. `cobalt_board_id` selects among `irq_tab_qube1`, `irq_tab_cobalt`, and `irq_tab_raq2`.
- Dependencies/integration: uses PCI fixup framework (`DECLARE_PCI_FIXUP_*`), GT64120 MMIO macros, board-local IRQ constants, and runtime PCI config writes.
- Risks/study notes: slot-indexed IRQ tables assume board wiring exactly; the Galileo timeout workaround is safety-critical per comments. Study the board-ID path first, because IRQ routing depends on it globally.

## `sources/bpf-next/arch/mips/pci/fixup-fuloong2e.c`
- Purpose: Lemote Fuloong 2E/VIA southbridge fixups plus IRQ routing.
- Key symbols/config: `sb_slot` records the southbridge slot dynamically; `pcibios_map_irq()` routes southbridge functions 2/3/5 specially and all others via `LOONGSON_IRQ_BASE + 25 + pin`. Multiple `loongson2e_686b_func*` fixups program ISA/IDE/audio/USB behavior.
- Dependencies/integration: depends on Loongson platform IRQ numbering and VIA/NEC device IDs through PCI fixup registration.
- Risks/study notes: many magic config offsets reflect chipset programming rather than generic PCI logic. Southbridge slot discovery is stateful and affects later IRQ routing.

## `sources/bpf-next/arch/mips/pci/fixup-ip32.c`
- Purpose: IRQ swizzle table for SGI IP32/MACE PCI devices.
- Key symbols/config: `irq_tab_mace` maps slot/pin to MACE interrupt lines; `pcibios_map_irq()` is a direct table lookup.
- Dependencies/integration: depends on IP32 interrupt constants from `<asm/ip32/ip32_ints.h>`.
- Risks/study notes: no bounds checking in the mapping helper; assumes enumerated slot/pin values match the documented topology.

## `sources/bpf-next/arch/mips/pci/fixup-lantiq.c`
- Purpose: Lantiq PCI platform hooks.
- Key symbols/config: no-op `pcibios_plat_dev_init()`, OF-driven `pcibios_map_irq()`.
- Dependencies/integration: uses `<linux/of_pci.h>` for IRQ parsing from device tree.
- Risks/study notes: same pattern as ATH79; DT integrity is the real source of truth.

## `sources/bpf-next/arch/mips/pci/fixup-lemote2f.c`
- Purpose: Lemote 2F/CS5536 IRQ routing and device-specific PCI fixups.
- Key symbols/config: `irq_tab` defines slot/pin to platform IRQ pin mapping; `pcibios_map_irq()` handles normal slots and special-cases CS5536 multifunction southbridge functions. Fixups program CS5536 ISA/IDE/audio/USB behavior and a NEC USB quirk.
- Dependencies/integration: depends on Loongson IRQ base, CS5536 register definitions, MSR helpers (`_rdmsr/_wrmsr`), and PCI fixup registration.
- Risks/study notes: logging suggests this code was used for bring-up/debug. CS5536 function-specific handling writes `PCI_INTERRUPT_LINE`, so routing and config-state are coupled.

## `sources/bpf-next/arch/mips/pci/fixup-malta.c`
- Purpose: Malta board IRQ routing and Intel PIIX4 host/southbridge quirks.
- Key symbols/config: `irq_tab` provides slot/pin swizzling; `pci_irq[]` is populated at runtime from PIIX4 PIRQ routing registers. Fixups configure PM I/O base, SERIRQ, IDE decode, delayed transaction support, ISA DMA top-of-memory, and special cycle handling.
- Dependencies/integration: uses PIIX4 register definitions from `<asm/mips-boards/piix4.h>` and standard PCI fixup hooks.
- Risks/study notes: routing is two-stage: logical PCI pin -> `PCIA..PCID` -> PIIX4-programmed ISA IRQ. If `pci_irq[]` is wrong or uninitialized, every downstream mapping is wrong.

## `sources/bpf-next/arch/mips/pci/fixup-rbtx4927.c`
- Purpose: IRQ swizzle logic for Toshiba RBTX4927.
- Key symbols/config: `rbtx4927_pci_map_irq()` rotates pin numbers differently for CardBus slot A23 vs backplane, and optionally for PICMG mode via `txx9_pci_option`.
- Dependencies/integration: depends on TXX9/TX4927 slot-numbering macros and board IRQ constants.
- Risks/study notes: no generic `pcibios_*` wrappers here; this looks intended for explicit use by board setup code. Swizzle math is compact but board-topology specific.

## `sources/bpf-next/arch/mips/pci/fixup-rc32434.c`
- Purpose: IRQ mapping and one early host-bridge fixup for RC32434.
- Key symbols/config: `irq_map[2][12]` maps bus/slot to IRQ groups; `rc32434_pci_early_fixup()` adjusts prefetch memory base/limit and cache line size for slot 6 on bus 0.
- Dependencies/integration: uses `DECLARE_PCI_FIXUP_HEADER(PCI_ANY_ID, PCI_ANY_ID, ...)`, so the fixup runs broadly but internally filters by slot/bus.
- Risks/study notes: broad fixup registration with narrow runtime condition is easy to overlook. IRQ result always adds `GROUP4_IRQ_BASE + 4`.

## `sources/bpf-next/arch/mips/pci/fixup-sb1250.c`
- Purpose: SiByte BCM1250-family PCI/HT bridge quirks.
- Key symbols/config: `quirk_sb1250_pci()` and `quirk_sp1011()` set finite TRDY timeouts; `quirk_sb1250_ht()` rewrites the HT bridge class; `quirk_sb1250_pci_dac()` walks the bus and disables DAC except on the HT subtree tracked by `sb1250_bus_dma_limit_exclude`.
- Dependencies/integration: uses PCI fixup framework plus `pci_walk_bus()` and DMA limit assignment via `dev->dev.bus_dma_limit`.
- Risks/study notes: the DAC exclusion logic is topology-sensitive and assumes one relevant HT bridge discovery path. Good file to study for how platform fixups constrain DMA addressing.

## `sources/bpf-next/arch/mips/pci/fixup-sni.c`
- Purpose: SNI board-family IRQ routing tables for multiple machine variants.
- Key symbols/config: large static slot/pin tables (`irq_tab_rm200`, `irq_tab_rm300d/e`, `irq_tab_pcit`, `irq_tab_pcit_cplus`), runtime board-type dispatch via `sni_brd_type`, and `is_rm300_revd()` to distinguish RM300 revisions.
- Dependencies/integration: depends on SNI board-type globals and IRQ constants from platform headers.
- Risks/study notes: `pcibios_map_irq()` mutates `slot` for one broken CPLUS wiring case by walking up `dev->bus->self`; that ancestry-dependent fixup is the subtle part.

## `sources/bpf-next/arch/mips/pci/msi-octeon.c`
- Purpose: Octeon MSI allocator and interrupt controller integration.
- Key symbols/config: allocation state lives in `msi_free_irq_bitmask` and `msi_multiple_irq_bitmask`; `arch_setup_msi_irq()` allocates aligned MSI blocks based on requested queue size, writes device MSI message address/data, and programs `PCI_MSI_FLAGS_QSIZE`. `arch_teardown_msi_irq()` frees contiguous allocations. `octeon_msi_initialize()` wires logical IRQs to PCI/PCIe MSI receiver registers and requests the top-level MSI interrupt lines.
- Dependencies/integration: depends on Octeon CSR definitions, `octeon_dma_bar_type`, logical IRQ constants (`OCTEON_IRQ_MSI_BIT0`...), generic MSI core hooks, and the irqchip API.
- Risks/study notes: allocation failure path degrades to one IRQ, then panics if still exhausted. Several paths panic on invalid teardown/setup state. PCI vs PCIe masking semantics differ sharply: PCIe supports per-bit mask/unmask, legacy PCI effectively does not.

## `sources/bpf-next/arch/mips/pci/ops-bcm63xx.c`
- Purpose: BCM63xx PCI/CardBus/PCIe config-space access backends.
- Key symbols/config: `postprocess_read()`/`preprocess_write()` implement subword extraction/update from 32-bit config cycles. `bcm63xx_setup_cfg_access()` programs MPI config-cycle registers. `bcm63xx_pci_ops` handles host PCI, `bcm63xx_cb_ops` emulates a fake CardBus bridge under `CONFIG_CARDBUS`, and `bcm63xx_pcie_ops` handles on-chip PCIe config accesses.
- Dependencies/integration: uses SoC-specific MPI/PCIe register helpers from `"pci-bcm63xx.h"`, platform globals like `pci_iospace_start`, and PCI fixup hooks for IO-window arbitration.
- Risks/study notes: the CardBus emulation is stateful (`fake_cb_bridge_regs`, assigned bus number, shared IO window) and much more than a normal config accessor. The 500us write delay and inability to observe completion are hardware quirks worth remembering.

## `sources/bpf-next/arch/mips/pci/ops-bonito64.c`
- Purpose: Bonito64 host bridge PCI config-space accessors.
- Key symbols/config: `bonito64_pcibios_config_access()` builds type 0/type 1 config addresses, programs `BONITO_PCIMAP_CFG`, clears/reads abort flags, and accesses memory-mapped config space. `bonito64_pci_ops` wraps this with subword read/modify/write logic.
- Dependencies/integration: depends on Bonito register macros from `<asm/mips-boards/bonito64.h>`.
- Risks/study notes: direct 8/16-bit accesses are impossible, so every subword write reads back a full dword first. Error signaling is via Bonito master/target-abort bits.

## `sources/bpf-next/arch/mips/pci/ops-gt64xxx_pci0.c`
- Purpose: Galileo GT64xxx PCI0 host bridge config accessors.
- Key symbols/config: `gt64xxx_pci0_pcibios_config_access()` writes `GT_PCI0_CFGADDR_OFS`, uses special read/write paths for device 0 on bus 0, and checks `GT_INTRCAUSE_*ABORT0` bits. `gt64xxx_pci0_ops` adds byte/word packing.
- Dependencies/integration: built around `<asm/gt64120.h>` register definitions.
- Risks/study notes: slot 31 on bus 0 is explicitly blocked because of a Galileo bug; device-0 special handling suggests host bridge self-access differs from normal devices.

## `sources/bpf-next/arch/mips/pci/ops-lantiq.c`
- Purpose: Lantiq PCI config-space accessors over a mapped EBU/config window.
- Key symbols/config: `ltq_pci_config_access()` validates only root-bus devices in a narrow devfn range, serializes through `ebu_lock`, byte-swaps accesses, and explicitly cleans a possible master-abort by writing back status through the SoC’s own config function.
- Dependencies/integration: depends on `ltq_pci_mapped_cfg`, `ebu_lock`, and low-level `ltq_r32/ltq_w32` helpers plus `"pci-lantiq.h"`.
- Risks/study notes: endian-swapping is built in; using the wrong access pattern elsewhere would misread config space. Access policy is restrictive: no secondary-bus support is visible here.

## `sources/bpf-next/arch/mips/pci/ops-loongson2.c`
- Purpose: Loongson PCI config-space access plus CS5536 MSR proxy helpers.
- Key symbols/config: `loongson_pcibios_config_access()` handles type 0/type 1 cycles, with a CS5536 special path that reroutes certain config accesses to `cs5536_pci_conf_read4/write4`. `_rdmsr()` and `_wrmsr()` expose CS5536 MSRs through PCI config registers under `CONFIG_CS5536`.
- Dependencies/integration: depends on Loongson controller registers/macros, optional CS5536 support, and exports `_rdmsr/_wrmsr` for other platform files.
- Risks/study notes: the CS5536 branch is easy to miss but platform-critical. Like Bonito, subword writes require dword RMW, and abort bits are the only error signal.

## `sources/bpf-next/arch/mips/pci/ops-mace.c`
- Purpose: SGI MACE PCI config-space accessors for IP32/O2.
- Key symbols/config: `mkaddr()` composes bus/devfn/reg; reads temporarily disable master-abort interrupts, access endian-swizzled byte/word lanes through `mace->pci.config_data`, acknowledge aborts, and fake one SCSI “ultra” bit in register `0x40`.
- Dependencies/integration: depends entirely on the global `mace` bridge registers from `<asm/ip32/mace.h>`.
- Risks/study notes: byte/word lane reversal is hardware-specific. The synthetic SCSI capability bit means config reads are not always literal hardware state.

## `sources/bpf-next/arch/mips/pci/ops-msc.c`
- Purpose: MSC01 host bridge PCI config accessors.
- Key symbols/config: `msc_pcibios_config_access()` programs `MSC01_PCI_CFGADDR/CFGDATA`, clears interrupt status bits before access, and checks master/target abort bits afterward. `msc_pci_ops` wraps byte/word/dword access.
- Dependencies/integration: uses `<asm/mips-boards/msc01_pci.h>` register macros.
- Risks/study notes: conventional pattern, but abort signaling is through the controller interrupt-status register rather than config readback.

## `sources/bpf-next/arch/mips/pci/ops-rc32434.c`
- Purpose: RC32434 PCI config-space accessors.
- Key symbols/config: `PCI_CFG_SET` writes the address register; `config_access()` does raw reads/writes. `read_config_dword()` has a retry loop for `PCI_VENDOR_ID` reads returning invalid all-ones/all-zeros patterns, with exponential `msleep()`.
- Dependencies/integration: depends on the memory-mapped `rc32434_pci` block and `rc32434_sync()`.
- Risks/study notes: the vendor-ID retry logic is hardware-specific and important for device discovery on slow-responding boards. Bus-0 slot scanning is capped at 21 to avoid daughterboard errors.

## `sources/bpf-next/arch/mips/pci/ops-sni.c`
- Purpose: Two SNI PCI config backends: `pcimt` ASIC-specific and `pcit` legacy x86-style CF8/CFC.
- Key symbols/config: `set_config_address()`/`pcit_set_config_address()` validate ranges and issue type-1 style accesses. `pcit_read()` probes for bus-0 device presence via a write-then-status check to avoid data bus errors.
- Dependencies/integration: depends on SNI MMIO/IO-port addresses from `<asm/sni.h>`.
- Risks/study notes: this file contains two distinct hardware paths; choosing the wrong `pci_ops` for a board would fail badly. Presence probing in `pcit_read()` is nonstandard but necessary.

## `sources/bpf-next/arch/mips/pci/ops-tx4927.c`
- Purpose: Toshiba TX4927/TX4938 PCI controller setup, config access, error handling, and diagnostics.
- Key symbols/config: `tx4927_pci_ops` uses `mkaddr()` plus endian-aware `icd_read*/write*` accessors. `tx4927_pcibios_setup()` parses boot arguments (`trdyto=`, `retryto=`, `gbwc=`). `tx4927_pcic_setup()` initializes GB<->PCI windows, controller state, interrupts, arbiter, and command bits. There are rich debug helpers and a PCI error IRQ handler.
- Dependencies/integration: tied to `struct pci_controller`, `struct tx4927_pcic_reg`, TXX9 globals (`txx9_pci_err_action`), and board-specific quirk registration.
- Risks/study notes: this is more than `pci_ops`; it is controller bring-up logic. Big-endian handling, arbitration modes, and the error-interrupt policy are the main study areas.

## `sources/bpf-next/arch/mips/pci/pci-alchemy.c`
- Purpose: full Alchemy Au1x00 PCI host controller driver, including config access, resource/controller registration, suspend/resume, and board hooks.
- Key symbols/config: `alchemy_pci_context` stores controller state, wired TLB config-window machinery, saved PM registers, and board callbacks. `config_access()` uses a wired TLB entry over `pci_cfg_vm` plus optional board-specific IDSEL assertion. Default IO/MEM resources are `alchemy_pci_def_*res`.
- Dependencies/integration: platform driver `"alchemy-pci"` consumes `struct alchemy_pci_platdata`, clock resources, PCI controller registration, `syscore` suspend/resume, and MIPS TLB manipulation helpers.
- Risks/study notes: the wired-TLB config-space mapping is the defining complexity here; resume must recreate it because firmware may wipe wired entries. Board hooks (`board_map_irq`, `board_pci_idsel`) are required to understand actual hardware routing.

## `sources/bpf-next/arch/mips/pci/pci-ar2315.c`
- Purpose: AR2315/AR2316 PCI host driver with config-space switching, DMA address translation, and IRQ-domain setup.
- Key symbols/config: `ar2315_pci_ctrl` owns MMR/config mappings, chained IRQ, `irq_domain`, and controller resources. `ar2315_pci_cfg_access()` toggles `AR2315_PCIMISC_CFG_SEL` to switch memory vs config cycles. DMA translation is customized by `phys_to_dma()`/`dma_to_phys()` using `AR2315_PCI_HOST_SDRAM_BASEADDR`.
- Dependencies/integration: platform driver `"ar2315-pci"` registers a `pci_controller`, initializes a local IRQ domain for `AR2315_PCI_IRQ_*`, and programs the host controller’s own BARs/command register.
- Risks/study notes: only one external device IRQ is surfaced (`slot ? 0 : apc->irq_ext`), matching the documented single-device topology. Config access and normal memory access share the same external window, so mode switching matters.

## `sources/bpf-next/arch/mips/pci/pci-ar71xx.c`
- Purpose: AR71xx PCI host controller driver with custom config-cycle registers and chained interrupt fanout.
- Key symbols/config: `ar71xx_pci_controller` owns config base, top-level IRQ, resource windows, and derived IRQ base. `ar71xx_pci_set_cfgaddr()` programs command/address registers with byte-lane-enable bits from `ar71xx_pci_ble_table`. `ar71xx_pci_check_error()` clears/optionally logs PCI and AHB bus errors.
- Dependencies/integration: depends on ATH79 reset/DDR helpers, platform resources, and the generic MIPS `pci_controller`.
- Risks/study notes: local vs bus config accesses differ in byte-lane placement. Interrupt delivery is split across `DEV0/1/2` and `CORE` bits and then remapped onto `ATH79_PCI_IRQ_BASE`.

## `sources/bpf-next/arch/mips/pci/pci-ar724x.c`
- Purpose: AR724X PCIe root-complex driver for a single downstream device.
- Key symbols/config: `ar724x_pci_controller` tracks link state and an AR7240-specific BAR0 workaround cache. Reads/writes only allow `devfn == 0`. `ar724x_pci_hw_init()` sequences PLL/reset/LTSSM bring-up and waits for link-up.
- Dependencies/integration: uses ATH79 reset/PLL helpers, platform resources (`ctrl_base`, `cfg_base`, `crp_base`), and chained interrupt setup.
- Risks/study notes: the BAR0 cache/WAR on AR7240 is the main subtlety: software returns the desired BAR value while hardware is programmed with a magic constant. Entire driver assumes a single endpoint.

## `sources/bpf-next/arch/mips/pci/pci-bcm1480.c`
- Purpose: BCM1480 native PCI host glue: config-space access, controller resources, and early bus registration.
- Key symbols/config: config space is a 16MB `ioremap()`ed window accessed with `READCFG32/WRITECFG32`. `bcm1480_bus_status` tracks host vs device mode. `bcm1480_controller` defines IO/MEM resources and `io_offset`.
- Dependencies/integration: init path reads firmware/system config to determine host mode, sets `pci_set_flags(PCI_PROBE_ONLY)`, maps IO space, and registers a static `pci_controller`.
- Risks/study notes: device-mode handling effectively hides bus-0 devices. This code assumes firmware assigned resources and only optionally enables expanded memory via a bridge register write.

## `sources/bpf-next/arch/mips/pci/pci-bcm1480ht.c`
- Purpose: BCM1480 HyperTransport support exposed through the PCI subsystem.
- Key symbols/config: mirrors the BCM1480 PCI file but for HT spaces: `ht_cfg_space`, `ht_eoi_space`, `bcm1480ht_controller`, and `bcm1480ht_can_access()`. Controller index is forced to `1`.
- Dependencies/integration: maps HT config/IO/special spaces, marks the bus enabled unconditionally because firmware may leave paths uninitialized, and registers a separate `pci_controller`.
- Risks/study notes: despite PCI-like glue, semantics are HT-specific; `ht_eoi_space` exists because level-sensitive HT interrupts need explicit EOI via MMIO.

## `sources/bpf-next/arch/mips/pci/pci-bcm47xx.c`
- Purpose: BCM47xx PCI platform-device initialization bridge for SSB/BCMA-based buses.
- Key symbols/config: `pcibios_map_irq()` returns `0`, while real setup happens in `pcibios_plat_dev_init()` by delegating to either `ssb_*` or `bcma_*` helpers and then storing `dev->irq`.
- Dependencies/integration: conditional on `CONFIG_BCM47XX_SSB` / `CONFIG_BCM47XX_BCMA`, and keyed by runtime `bcm47xx_bus_type`.
- Risks/study notes: IRQ mapping is intentionally deferred to bus-framework-specific helpers; the generic `pcibios_map_irq()` return value is not informative on its own.
