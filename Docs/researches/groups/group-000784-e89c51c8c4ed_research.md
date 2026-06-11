## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_scd.h`
- Purpose: register/bitfield catalog for the Sibyte SB1250 System Control/Debug block, covering system revision/config, watchdogs, timers, trace, traps, mailbox, perf counters, and error reporting.
- Important symbols: pervasive `_SB_MAKEMASK/_SB_MAKEVALUE/_SB_GETVALUE` usage from `sb1250_defs.h`; `SYS_SOC_TYPE()` normalizes alternate BCM1250 SOC encodings; revision constants distinguish BCM1250/112x/1480 steppings; many features are gated by `SIBYTE_HDR_FEATURE*`.
- Integration: this header is the ABI contract for low-level board support, early boot, platform drivers, debug tooling, and assembly paths needing exact register layouts.
- Risks/study notes: several visible defects matter because this file is pure hardware ABI. `G_SCD_TREVT_DATAID()` references `M_SCD_TREVT_DATID` (typo, undefined), and `K_SYS_REVISION_PASS3` aliases `K_SYS_REVISION_BCM1250_PASS3` before that macro is defined. Feature-gated fields mean callers must match chip stepping or they may touch nonexistent bits.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_smbus.h`
- Purpose: SMBus controller register definitions for frequency setup, control/status, start/command formatting, data/PEC registers, and extended formats on newer steppings.
- Important symbols: bus clock presets `K_SMB_FREQ_*`; transaction type field `S_SMB_TT` and `K_SMB_TT_*`; newer extended transfer/address/data format fields behind `SIBYTE_HDR_FEATURE(1250, PASS2) || ...`.
- Integration: consumed by SMBus/I2C controller code to build command words and decode controller state without open-coded shifts.
- Risks/study notes: feature guards mean command format differs by chip revision; callers must not assume `DFMT/AFMT/DIR` exist. `V_SPEC_MB(x)` is likely a naming typo for PEC value generation and can confuse readers/searches.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_syncser.h`
- Purpose: bit definitions for SB1250 synchronous serial/HDLC-style block: mode, clocking, command, DMA enable, status, and sequencer entry format.
- Important symbols: `M_SYNCSER_HDLC_EN`, loopback/loop-mode controls, separate RX/TX sync/clock polarity and delay fields, and descriptor/EOF/error status bits.
- Integration: enables a driver to construct control words for serial framing and DMA without hard-coded constants.
- Risks/study notes: `V_SYNCSER_FLAG_NUM` is malformed and uses `x` without a macro parameter list, so consumers cannot safely use it as written. This is a good indicator to verify any downstream code avoids or works around that macro.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_uart.h`
- Purpose: DUART register map and field definitions for character size, parity, stop bits, channel modes, commands, interrupts, GPIO-like pins, and optional FIFO-full interrupt control.
- Important symbols: mode register helpers (`V_DUART_BITS_PER_CHAR_*`, parity mode values), command encodings (`K_DUART_MISC_CMD_*`), interrupt masks/status groups for A/B channels, and baud formula `V_DUART_BAUD_RATE(x)`.
- Integration: supports serial console and runtime UART drivers on Sibyte platforms; the header exposes the exact software-visible programming model of the DUART block.
- Risks/study notes: several reserved-bit macros explicitly say “must be zero”; consumers must preserve/reset them correctly. `V_DUART_BAUD_RATE(x)` bakes in a 100 MHz clock assumption, so platform clock mismatches would need a different formula upstream.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sentosa.h`
- Purpose: tiny board-description header for Sentosa/Rhone SBC variants.
- Important symbols/configuration: selects `SIBYTE_BOARD_NAME` from `CONFIG_SIBYTE_SENTOSA` or `CONFIG_SIBYTE_RHONE`; Rhone adds LED chip-select constants; `K_GPIO_DBG_LED` fixes the debug LED GPIO line.
- Integration: included by board-specific code to derive static platform wiring and product naming.
- Risks/study notes: definitions are purely config-conditional and mutually dependent on Kconfig; incorrect board config changes hardware wiring assumptions at compile time.

## `sources/bpf-next/arch/mips/include/asm/sibyte/swarm.h`
- Purpose: board-description header for SWARM, LittleSur, and CRhone Sibyte boards.
- Important symbols/configuration: `SIBYTE_BOARD_NAME`, `SIBYTE_HAVE_PCMCIA`, `SIBYTE_HAVE_IDE`, `SIBYTE_DEFAULT_CONSOLE`, plus chip-select/GPIO/IRQ constants for LEDs, IDE, and PCMCIA.
- Integration: gives board support code compile-time feature flags and physical mapping constants instead of runtime probing.
- Risks/study notes: `#ifdef SIBYTE_HAVE_*` depends on macros defined earlier in this same header, so config choice strongly changes available symbols. Physical addresses are board literals, so reuse outside these boards would be incorrect.

## `sources/bpf-next/arch/mips/include/asm/sigcontext.h`
- Purpose: extends the UAPI signal context definition with `sigcontext32` for 64-bit or NABI32 kernels handling 32-bit user signal frames.
- Important symbols: `struct sigcontext32` preserves register/FPU state, DSP status, hi/lo accumulators, and legacy compatibility fields.
- Integration: part of signal delivery/return ABI glue between kernel signal code and 32-bit user processes on 64-bit-capable MIPS ABIs.
- Risks/study notes: comments mark multiple fields as unused or repurposed historical slots, so layout stability matters more than semantics; this is ABI-sensitive and should not be reordered.

## `sources/bpf-next/arch/mips/include/asm/signal.h`
- Purpose: MIPS architecture signal wrapper around UAPI plus ABI-specific helpers and declarations for FP context save/restore and resume handling.
- Important symbols/configuration: `sig_uses_siginfo(ka, abi)` varies with `CONFIG_MIPS32_O32`, `CONFIG_64BIT`, and `CONFIG_TRAD_SIGNALS`; exports `protected_save_fp_context`, `protected_restore_fp_context`, and `do_notify_resume`.
- Integration: central include for arch signal internals; determines whether legacy handlers receive `siginfo`.
- Risks/study notes: `sig_uses_siginfo` is policy-sensitive and config-sensitive, so behavior differs across kernel builds. This is easy to misread because on many non-o32 cases it always returns true.

## `sources/bpf-next/arch/mips/include/asm/sim.h`
- Purpose: emits assembly trampolines that save callee-saved “static” registers before tail-jumping into another symbol, split for 32-bit and 64-bit builds.
- Important symbols: `save_static_function(symbol)` macro, `PT_R*` offsets from `asm-offsets.h`, and stringification helpers `__str/__str2`.
- Integration: used where assembly wrappers must preserve register state across entry paths, likely in simulator/firmware glue or exception-related code.
- Risks/study notes: correctness depends entirely on `PT_R*` offsets matching the active `pt_regs` layout. This macro injects global symbols into `.text`, so duplicate use on the same symbol name would collide.

## `sources/bpf-next/arch/mips/include/asm/smp-cps.h`
- Purpose: definitions for MIPS CPS (Coherent Processing System) SMP boot/power-management support.
- Important symbols: boot configuration structs `vpe_boot_config`, `core_boot_config`, `cluster_boot_config`; `CPS_ENTRY_PATCH_INSNS`; APIs for core boot/init, VPE boot, PM save/restore, and exception entry symbols.
- Integration: shared contract between CPS SMP implementation, early boot code, and assembly that references cluster/core/VPE boot state.
- Risks/study notes: structure contents are low-level boot data, so races and memory placement matter. Under `!CONFIG_MIPS_CPS`, `mips_cps_smp_in_use()` compiles to `false`, letting common code test availability cheaply.

## `sources/bpf-next/arch/mips/include/asm/smp-ops.h`
- Purpose: abstracts platform-specific SMP operations behind `struct plat_smp_ops`.
- Important symbols/configuration: function table covers IPI send, secondary boot, CPU prep, hotplug, and kexec; helpers `register_up_smp_ops`, `register_vsmp_smp_ops`, `register_cps_smp_ops` are config-gated and return `-ENODEV` when unavailable.
- Integration: common MIPS SMP core calls through `mp_ops` while individual platforms register one implementation.
- Risks/study notes: most helpers assume `mp_ops` has been registered before use. The design is intentionally minimalistic but leaves null-function risks to initialization order.

## `sources/bpf-next/arch/mips/include/asm/smp.h`
- Purpose: core MIPS SMP interface for CPU mapping, IPI action codes, sibling/core masks, and helpers for reschedule/call-function IPIs and hotplug.
- Important symbols: `raw_smp_processor_id()`, `__cpu_number_map`, `__cpu_logical_map`, `SMP_RESCHEDULE_YOURSELF`, `SMP_CALL_FUNCTION`, `SMP_ICACHE_FLUSH`, `cpu_coherent_mask`.
- Integration: this is the main arch-facing SMP header included broadly across the MIPS kernel.
- Risks/study notes: `raw_smp_processor_id()` explicitly blocks VDSO use via a compile-time error helper. Most helpers dereference `mp_ops` directly, so early boot ordering remains important.

## `sources/bpf-next/arch/mips/include/asm/sn/addrs.h`
- Purpose: high-level SGI SN address-space and node-address conversion layer, with aliases for node-local/remote hub spaces and fixed low-memory structures.
- Important symbols: `NASID_*` helpers, `TO_NODE_*`, `NODE_SWIN_ADDR`, `LOCAL_HUB_*`/`REMOTE_HUB_*`, and KLDIR-derived address macros like `LAUNCH_ADDR`, `NMI_ADDR`, `KLCONFIG_ADDR`, `GDA_ADDR`.
- Integration: foundational address algebra for nearly every SGI SN/IP27 subsystem; other SN headers build on these macros instead of open-coding XKPHYS/node offsets.
- Risks/study notes: many macros assume XKPHYS versus physical addresses explicitly; misuse of address class is an easy bug source. Several behaviors vary by `CONFIG_SGI_IP27`/`IP35`, so only a subset exists on a given platform.

## `sources/bpf-next/arch/mips/include/asm/sn/agent.h`
- Purpose: SGI SN hub/NIC access helpers layered over remote hub register addressing.
- Important symbols: `HUB_NIC_ADDR`, `SET_HUB_NIC`, `GET_HUB_NIC`, and “my CPU” wrappers.
- Integration: tiny convenience layer for reading/writing hub NIC/microlan state based on CPU-to-node mapping.
- Risks/study notes: macro bodies use `HUB_S/HUB_L`, but those accessors are not defined in this file; callers rely on the included hub headers to provide them. IP27-only address macro gating means this is not uniform across all SN variants.

## `sources/bpf-next/arch/mips/include/asm/sn/arch.h`
- Purpose: SGI SN architectural identity/types glue.
- Important symbols: `cputonasid(cpu)`, `cputoslice(cpu)`, and invalid sentinel values for NASID/PNODE/module/partition.
- Integration: provides generic macros over platform-populated `sn_cpu_info`, used by higher-level SN code without directly depending on implementation details.
- Risks/study notes: `sn_cpu_info` is assumed external and correctly initialized elsewhere; this header is a thin adapter, not a standalone implementation.

## `sources/bpf-next/arch/mips/include/asm/sn/fru.h`
- Purpose: simple FRU-style confidence data structures for memory, CPU, and PCI fault attribution.
- Important symbols: `confidence_t`, `kf_mem_t`, `kf_cpu_t`, `kf_pci_bus_t`, and maximum DIMM/PCI device counts.
- Integration: likely used by diagnostics/error-reporting code to communicate “how likely this component is bad.”
- Risks/study notes: this is data-only and intentionally small; max counts are fixed compile-time assumptions, so format is not generalized.

## `sources/bpf-next/arch/mips/include/asm/sn/gda.h`
- Purpose: defines the Global Data Area shared between PROM, SYMMON, and kernel on SGI SN systems.
- Important symbols: `gda_t`, layout offsets for assembly, `GDA_VERSION`, `GDA` accessor, and PROM operation request codes like `PROMOP_HALT`, `PROMOP_REBOOT`, `PROMOP_IMODE`.
- Integration: firmware/kernel handoff structure carrying master CPU, hooked exception handlers, partition info, symbol tables, and NASID table.
- Risks/study notes: layout is firmware ABI; fields are versioned and comments indicate compatibility assumptions. `PROMOP_REG` ties PROM requests to a specific PI register location, so misuse has hardware effects.

## `sources/bpf-next/arch/mips/include/asm/sn/intr.h`
- Purpose: interrupt helper macros and fixed interrupt-level assignments for SGI hub-based systems.
- Important symbols: `LOCAL_HUB_SEND_INTR`, `LOCAL_HUB_CLR_INTR`, remote equivalents, and hard-coded interrupt numbers for reschedule/call/TLB/debug/error sources.
- Integration: used by low-level interrupt/IPI code to manipulate hub interrupt pending registers reliably.
- Risks/study notes: clear macros intentionally force a readback to avoid losing interrupts due to posted writes; that ordering detail is the main behavioral content here.

## `sources/bpf-next/arch/mips/include/asm/sn/io.h`
- Purpose: SGI SN I/O translation-table definitions for mapping hub big windows to I/O or memory spaces.
- Important symbols: `IIO_ITTE_*` fields, `IIO_ITTE_PUT`, `IIO_ITTE_DISABLE`, `IIO_IOPRB(_x)`.
- Integration: used by hub/bridge setup code to program outbound window translations.
- Risks/study notes: `IIO_ITTE_DISABLE` appears to pass arguments to `IIO_ITTE_PUT` in the wrong order, which is worth checking carefully before relying on it. Big-window and widget-field widths are architecture-specific.

## `sources/bpf-next/arch/mips/include/asm/sn/ioc3.h`
- Purpose: exhaustive IOC3 register-layout and bit-definition header for SGI SN IOC3 multifunction ASIC: serial, SuperIO, Ethernet, keyboard/mouse, GPIO, SSRAM, bytebus, and PCI config.
- Important symbols: register structs (`ioc3`, `ioc3_ethregs`, `ioc3_serialregs`, etc.), RX/TX descriptor formats, and a large set of control/status bit masks for serial DMA, Ethernet rings, GPIO, MDIO, interrupts, and SuperIO accesses.
- Integration: this is the hardware ABI for IOC3 drivers; structure packing and offset comments directly model MMIO space.
- Risks/study notes: duplicated macro names exist (`PCI_SCR_DROP_MODE_EN` appears twice) but with the same value; the struct layout assumes natural compiler packing for the shown field types, so this is a header where type-width stability matters.

## `sources/bpf-next/arch/mips/include/asm/sn/irq_alloc.h`
- Purpose: tiny data carrier for SGI SN IRQ allocation requests.
- Important symbols: `struct irq_alloc_info` with controller pointer, NASID, and pin.
- Integration: likely passed between irqdomain/allocator code and platform-specific interrupt routing logic.
- Risks/study notes: depends on `nasid_t` being visible before inclusion; this file itself does not include the defining header.

## `sources/bpf-next/arch/mips/include/asm/sn/klconfig.h`
- Purpose: major SGI firmware configuration-schema header for discovered boards, components, links, and diagnostics in the KLCONFIG area.
- Important symbols: `kl_config_hdr_t`, `lboard_t`, `klinfo_t`, many component structs (`klcpu_t`, `klhub_t`, `klmembnk_t`, `klxbow_t`, `klbri_t`, `klioc3_t`, `klrou_t`, etc.), board/component class/type enums, and traversal macros such as `KLCF_NEXT`, `KLCF_COMP`.
- Integration: core firmware-to-kernel hardware inventory ABI. Board discovery, console setup, topology walking, and device enablement all depend on these offsets and type codes.
- Risks/study notes: comments explicitly warn that assembly and PROM depend on structure layout. There is visible drift/bit-rot in this imported header: `KLCLASS_IOBRICK` is referenced but not defined in the visible excerpt, and several external forward types are assumed from elsewhere.

## `sources/bpf-next/arch/mips/include/asm/sn/kldir.h`
- Purpose: generic kernel low-directory entry definition and fixed offsets for directory fields.
- Important symbols: `KLDIR_MAGIC`, `KLDIR_ENT_SIZE`, `KLDIR_MAX_ENTRIES`, and `struct kldir_ent_s` with offset/pointer/size/count/stride metadata.
- Integration: a common metadata format used by `sn/addrs.h` and platform-specific `sn0/kldir.h` to locate other low-memory firmware structures.
- Risks/study notes: the last 16 bytes are reserved but documented as partition-info storage for some entries, so consumers should not assume they are inert padding.

## `sources/bpf-next/arch/mips/include/asm/sn/klkernvars.h`
- Purpose: minimal description of per-node kernel variable placement metadata.
- Important symbols: `KV_MAGIC`, field offsets for assembly, and `kern_vars_t` carrying RO/RW NASIDs and base addresses.
- Integration: used with mapped-kernel support and low-memory discovery of replicated kernel segments.
- Risks/study notes: small, layout-sensitive firmware/kernel contract; no helper macros beyond offsets and magic.

## `sources/bpf-next/arch/mips/include/asm/sn/launch.h`
- Purpose: describes the per-CPU launch mailbox used by the master processor to start slave work on SGI SN systems.
- Important symbols: `launch_t`, `LAUNCH_MAGIC`, state values, field offsets for assembly, and PROM entry-point macros (`LAUNCH_SLAVE`, `LAUNCH_WAIT`, `LAUNCH_POLL`, `LAUNCH_LOOP`, `LAUNCH_FLASH`).
- Integration: central to secondary CPU bring-up and PROM-mediated CPU control on IP27.
- Risks/study notes: correctness depends on complement-address validation (`call_addr_c`) and fixed low-memory placement. The structure is padded to a PROM-defined size, so layout is fixed ABI.

## `sources/bpf-next/arch/mips/include/asm/sn/mapped_kernel.h`
- Purpose: address-translation helpers for mapped-kernel builds where RO and RW kernel segments are virtually separated but loaded contiguously.
- Important symbols/configuration: `CONFIG_MAPPED_KERNEL` changes the physical conversion formulas; helpers map RO/RW kernel virtual addresses to physical and K0 addresses using `hub_data(n)->kern_vars`.
- Integration: used by low-level boot/relocation code that must translate compile-time virtual addresses back to actual node-local physical placements.
- Risks/study notes: the 16 MiB RW offset is baked into the arithmetic and must match linker-script behavior exactly. This header is tightly coupled to kernel image layout.

## `sources/bpf-next/arch/mips/include/asm/sn/nmi.h`
- Purpose: defines the non-maskable interrupt mailbox format plus register-save layout for SGI SN systems.
- Important symbols: `nmi_t`, `NMI_MAGIC`, assembly offsets, and `struct reg_struct` with explicit offset macros `R0_OFF` through `NMISR_OFF`.
- Integration: shared by kernel and PROM/NMI handlers to communicate callback requests and to interpret saved register frames in low memory.
- Risks/study notes: layout is doubly ABI-sensitive because both C and assembly consume it. The complement-call-address scheme mirrors `launch.h` and exists to guard against spurious interrupts.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/addrs.h`
- Purpose: SN0/IP27-specific node-addressing constants, window sizes, PROM memory map, and fixed addresses for low-level firmware vectors and buffers.
- Important symbols: node-size/NASID geometry, `NODE_SWIN_BASE`, big-window helpers, PROM vector addresses like `IP27PROM_*`, and special low-memory areas such as `CACHE_ERR_EFRAME`.
- Integration: specializes the generic SN address layer for SN0 hub systems and is included by many other SN0 headers.
- Risks/study notes: many definitions are build-mode dependent (`CONFIG_SGI_SN_N_MODE`, `PROM`, workaround macros). `BWIN_SIZE` uses `1 << BWIN_SIZE_BITS`, which looks suspicious against the accompanying “size bits” naming and deserves verification if used algebraically.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/arch.h`
- Purpose: basic SN0 architectural sizing constants.
- Important symbols: `MAXCPUS`, `MAX_NASIDS`, region limits, `MAX_MEM_SLOTS`, `SLOT_SHIFT`, `CPUS_PER_NODE`.
- Integration: used throughout SN0 topology and memory-discovery code to size tables and reason about hardware limits.
- Risks/study notes: several limits change with `CONFIG_SGI_SN_N_MODE`, so consumers must not treat them as universal across all SN0 builds.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hub.h`
- Purpose: top-level SN0 hub include that aggregates PI/MD/IO/NI register headers and exposes chip IDs/revisions plus `get_nasid()`.
- Important symbols: `HUB_PASSWORD`, revision constants, `GET_NASID_ASM`, and inline `get_nasid()` built from `NI_STATUS_REV_ID`.
- Integration: the standard entry point for hub register programming on SN0.
- Risks/study notes: everything here assumes the included `LOCAL_HUB_L` stack is valid. `get_nasid()` is cheap but hardware-backed, so it is only meaningful after hub MMIO access is live.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubio.h`
- Purpose: register and bitfield definitions for the SN0 hub I/O interface, including widget control/status, LLP, ITTE/PRB/CRB/BTE machinery, and performance counters.
- Important symbols: readable aliases like `IIO_WIDGET_*`, BTE register families, CRB register unions (`icrba_t`, `icrbb_t`, `icrbc_t`, `icrbd_t`), ITTE/PRTE constants, and widget-count/window constants.
- Integration: the hardware contract for hub-side I/O subsystem management, error handling, and DMA engine control.
- Risks/study notes: comments explicitly warn CRB writes are dangerous unless the subsystem is quiesced. There are visible typos/fragility signals: `IIO_WCR_WID_GET` references `III_WCR`, and field aliases/multiple hub-revision unions imply code must know which silicon format applies.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubmd.h`
- Purpose: register and data-format definitions for the SN0 hub memory/directory subsystem: memory config, refresh, migration, directory/protection entries, MLAN, errors, LEDs, and perf counters.
- Important symbols: `MD_*` register offsets, DIMM size encodings, directory state/protection encodings, migration threshold helpers, and structured views of dir/mem/protocol error registers.
- Integration: central for memory controller bring-up, error decoding, page migration policy, and directory inspection/debugging.
- Risks/study notes: this is another firmware-grade ABI header. There are visible mistakes that merit caution: `MMCE_lONG_PACK_SHFT` case typo in `MMCE_LONG_PACK_MASK`, and `MLAN_PHI0_MASK` appears to shift by `MLAN_PHI1_SHFT` instead of `MLAN_PHI0_SHFT`.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubni.h`
- Purpose: SN0 hub network-interface register definitions, routing-table formats, vector PIO controls, aging controls, and LLP error fields.
- Important symbols: `NI_STATUS_REV_ID` fields (`NSRI_*`), vector PIO types/status, age-control fields, port-parameter/error masks, routing-table sizes, and `get_region_shift()`.
- Integration: used by routing setup, inter-node transport, error handling, and any code that needs node-ID or link-status information from the hub NI block.
- Risks/study notes: comments stress these registers were subject to change pre-tapeout, which explains the heavy bitfield macro style. `get_region_shift()` derives addressing mode dynamically from hardware state.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubpi.h`
- Purpose: SN0 processor-interface register map for protection, interrupt delivery, timers, graphics, and error spool/status handling.
- Important symbols: `PI_INT_*`, `PI_CC_*`, real-time/profile counter registers, extensive `PI_ERR_*` field definitions, error unions `pi_err_stack_t/pi_err_stat0_t/pi_err_stat1_t`, and interrupt-pending constants like `HUB_IP_RT`.
- Integration: fundamental header for local CPU interrupt control, cross-calls, error reporting, and timer facilities on the hub.
- Risks/study notes: error-status layout is nontrivial and split across multiple words; callers must interpret `WRBRRB` and error type together. This header is dense but clearly maps the hardware’s interrupt/error model.

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/kldir.h`
- Purpose: SN0-specific low-memory directory layout and fixed offsets/counts for launch, KLCONFIG, NMI, GDA, symmon stack, and other boot structures.
- Important symbols: `IP27_*_OFFSET/SIZE/COUNT/STRIDE`, `IO6_GDA_*`, and NMI register/eframe offsets.
- Integration: used by PROM and kernel to agree on where critical per-node low-memory structures live during boot and runtime.
- Risks/study notes: comments document both boot-only and permanent memory maps; some constants are only valid under `PROM`, reinforcing that this is a shared firmware/kernel schema rather than generic kernel code.

## `sources/bpf-next/arch/mips/include/asm/sn/types.h`
- Purpose: basic SGI SN scalar type aliases.
- Important symbols: `cpuid_t`, `nasid_t`, `partid_t`, `moduleid_t`, `vertex_hdl_t`.
- Integration: foundational type layer for all SN headers.
- Risks/study notes: very small but central; note the signed narrow types for NASID/partition/module IDs, which affects sentinel usage and packing.

## `sources/bpf-next/arch/mips/include/asm/sni.h`
- Purpose: platform header for Siemens Nixdorf (SNI) MIPS systems, defining board IDs, CPU IDs, ASIC PCI register addresses, IRQ assignments, IDPROM layout, and init hooks.
- Important symbols/configuration: many `PCIMT_*` MMIO addresses split by endianness, `IT_*` interrupt-pending bits, EISA/PCI interrupt numbers, IDPROM offsets, and board-specific init/irq-init prototypes.
- Integration: used by SNI platform code for board detection, ASIC programming, and IRQ routing.
- Risks/study notes: address definitions are endianness-sensitive and duplicated per mode; this header assumes fixed physical mappings and legacy hardware behavior.

## `sources/bpf-next/arch/mips/include/asm/socket.h`
- Purpose: MIPS override of socket type enumeration for binary compatibility.
- Important symbols: arch-local `enum sock_type` plus `ARCH_HAS_SOCKET_TYPES`.
- Integration: ensures MIPS userspace ABI matches expected numeric socket-type values even if the generic kernel enum differs.
- Risks/study notes: ABI header by design; values must remain stable. The explicit override is why this file exists despite a generic Linux definition.

## `sources/bpf-next/arch/mips/include/asm/sparsemem.h`
- Purpose: sparsemem architecture sizing for MIPS.
- Important symbols/configuration: `SECTION_SIZE_BITS` is 29 on 64 KiB-page huge-TLB builds, otherwise 28; `MAX_PHYSMEM_BITS` is 48.
- Integration: feeds generic sparse memory model code with MIPS section granularity and address-space limits.
- Risks/study notes: small but important for memmap scaling; section size changes with config, so sparsemem behavior is not uniform across all MIPS builds.

## `sources/bpf-next/arch/mips/include/asm/spinlock.h`
- Purpose: MIPS spinlock wrapper around generic queued spinlocks and queued rwlocks.
- Important symbols: MIPS-specific `queued_spin_unlock()` that does `mmiowb()` before `smp_store_release(&lock->locked, 0)`.
- Integration: plugs architecture ordering requirements into generic qspinlock infrastructure.
- Risks/study notes: the explicit `mmiowb()` implies MMIO write completion is part of unlock semantics on MIPS. This is performance-sensitive core concurrency code, though the visible logic is intentionally tiny.

## `sources/bpf-next/arch/mips/include/asm/spinlock_types.h`
- Purpose: type-only include wrapper for generic qspinlock/qrwlock structures on MIPS.
- Important symbols: imports `asm-generic/qspinlock_types.h` and `asm-generic/qrwlock_types.h`.
- Integration: separates type declarations from behavior implementation, matching common kernel header layering.
- Risks/study notes: no local logic; value is purely in include ordering and arch namespace consistency.

## `sources/bpf-next/arch/mips/include/asm/spram.h`
- Purpose: compile-time wrapper for scratchpad RAM initialization support.
- Important symbols/configuration: `spram_config()` is extern when `CONFIG_MIPS_SPRAM` is enabled, otherwise an empty inline stub.
- Integration: lets generic or platform code call scratchpad setup unconditionally without ifdefs.
- Risks/study notes: very standard optional-feature pattern; behavior is binary present/absent with no visible parameters or state here.
