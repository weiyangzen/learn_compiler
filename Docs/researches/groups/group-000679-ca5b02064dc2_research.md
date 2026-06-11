## `sources/bpf-next/arch/alpha/kernel/setup.c`
- Alpha early-boot and platform selection code: initializes `hwrpb`, parses boot args, selects `alpha_mv`, discovers memory, reserves kernel/initrd ranges, sets caches, default console/root device, and enters SMP/paging setup.
- Key symbols: exported globals `hwrpb`, `alpha_mv`, `__direct_map_base/__size`, `alpha_using_srm`, `boot_cpuid`; boot tunables `mem_size_limit`, `alpha_agpgart_size`, `srmcons_output`, `alpha_verbose_mcheck`; machine-vector selectors `get_sysvec`, `get_sysvec_byname`, `get_sysnames`.
- Dependencies/integration: consumes Alpha firmware data structures (`HWRPB`, memdesc, percpu structs), SRM callback console helpers, memblock, PCI hose list, sysrq/panic notifiers, and per-platform `alpha_machine_vector` implementations defined in the `sys_*.c` files.
- Risks/study notes: system identification is table-driven and partly heuristic (`ssn` string checks for `MILO`/`QEMU`); memory is forcibly capped at 32 GiB unless overridden or discontig memory is used; cache sizing uses probing and hardcoded CPU-family assumptions; `/proc/cpuinfo` ABI depends on exact frame/layout strings and cache-shape encoding.

## `sources/bpf-next/arch/alpha/kernel/signal.c`
- Alpha signal delivery/return implementation, including OSF/1 compatibility syscalls and Linux `rt_sigaction`, plus user-frame construction and syscall-restart handling.
- Important symbols: `osf_sigprocmask`, `osf_sigaction`, `rt_sigaction`, `do_sigreturn`, `do_rt_sigreturn`, `setup_frame`, `setup_rt_frame`, `restore_sigcontext`, `do_work_pending`; ABI structs `sigframe` and `rt_sigframe`; hardcoded trampoline instructions `INSN_*`.
- Dependencies/integration: tightly coupled to Alpha register layout (`pt_regs`, `switch_stack`, `wrusp/rdusp`), ptrace breakpoint helpers, `signal_setup_done`, saved FPU state in `current_thread_info()->fp`, and syscall exit path through `ret_from_sys_call`.
- Risks/study notes: frame layout is ABI-sensitive (`compile_time_assert` on `rt_sigframe` offset); non-RT path assumes `_NSIG_WORDS == 1`; user trampolines are emitted onto the signal stack when no restorer is supplied; restore failures deliberately convert to `SIGSEGV`.

## `sources/bpf-next/arch/alpha/kernel/smc37c669.c`
- Driver-like early-init code for the SMC37c669 Super I/O controller, including an embedded register-definition block and routines to detect, shadow-configure, enable, disable, and print device state.
- Important symbols/config: function IDs `SERIAL_0..IDE_0`, defaults like `COM1_BASE`, translation tables `SMC37c669_*_irq_table`/`drq_table`, shadow state `local_config[]`, low-level config helpers `SMC37c669_config_mode/read_config/write_config`, top-level `SMC669_Init(index)`.
- Dependencies/integration: uses raw ISA I/O (`inb/outb`), early IRQ disabling via `local_irq_save`, Alpha platform init hooks call `SMC669_Init` from certain machine vectors (`sys_dp264`, `sys_miata`, `sys_sx164`).
- Risks/study notes: file mixes hardware spec and implementation, so register semantics live here instead of a shared header; enable/disable is implemented by remapping resources, not true power gating; spinlock only protects the two-byte config-entry sequence, not full multi-register transactions; IRQ/DRQ translation is platform-table-dependent, with `index` selecting alternate routing for Monet.

## `sources/bpf-next/arch/alpha/kernel/smc37c93x.c`
- Minimal early-init support for SMC FDC37C93X “Ultra I/O” chips used on some Alpha boards; it detects config mode, enables serial/parallel/keyboard/FDC logical devices, and leaves IDE alone.
- Important symbols: `SMCConfigState`, `SMCDetectUltraIO`, `SMCEnableDevice`, `SMCEnableKYBD`, `SMCEnableFDC`, `SMC93x_Init`; constants for logical devices, config registers, and default COM/LPT interrupts.
- Dependencies/integration: raw port I/O only; called from `alphapc164_init_pci()` in `sys_cabriolet.c`, with interrupts locally disabled during the whole programming sequence.
- Risks/study notes: configuration is hardcoded to default port/IRQ choices; detection retries fixed addresses `0x3F0` and `0x370`; no abstraction for per-board routing differences; unlike `smc37c669.c`, this code has no shadow config/state reconciliation.

## `sources/bpf-next/arch/alpha/kernel/smp.c`
- Alpha SMP bring-up, IPI dispatch, and cross-CPU TLB/icache maintenance. It boots secondaries via HWRPB/SRM console messaging and wires architecture-specific IPI behavior into generic SMP code.
- Important symbols: `cpu_data[]`, `ipi_data[]`, `smp_callin`, `setup_smp`, `smp_prepare_cpus`, `__cpu_up`, `handle_ipi`, `send_ipi_message`, `smp_imb`, `flush_tlb_*`; IPI types `IPI_RESCHEDULE`, `IPI_CALL_FUNC`, `IPI_CPU_STOP`.
- Dependencies/integration: depends on firmware-owned HWRPB/percpu blocks, Alpha PAL/HWPCB setup, machine-vector hooks like `alpha_mv.smp_callin`, generic Linux CPU hotplug/startup, and mm-context/TLB helpers.
- Risks/study notes: secondary startup is timeout-heavy and SRM-console-mediated; `smp_secondary_alive` is a simple handshake variable, so ordering barriers matter; interrupt/TLB logic assumes Alpha ASN semantics; firmware messaging (`txrdy/rxrdy`, `ipc_buffer`) is very platform-specific and brittle.

## `sources/bpf-next/arch/alpha/kernel/srm_env.c`
- Procfs module exposing SRM firmware environment variables for read/write access under `/proc/srm_environment`.
- Important symbols/config: directory names `BASE_DIR`, `NAMED_DIR`, `NUMBERED_DIR`; known-variable table `srm_named_entries`; proc handlers `srm_env_proc_show`, `srm_env_proc_write`; SRM callbacks `callback_getenv`, `callback_setenv`, `callback_save_env`.
- Dependencies/integration: only works when `alpha_using_srm` is true; uses procfs `proc_create_data` with the variable ID stored as inode private data; ties kernel/userspace to SRM callback ABI status encoding.
- Risks/study notes: writes copy at most one page and immediately persist via `callback_save_env`; SRM callback status is decoded via top bits rather than named constants; numbered view creates all IDs `0..255` regardless of whether a variable exists.

## `sources/bpf-next/arch/alpha/kernel/srmcons.c`
- SRM callback-backed console and TTY driver used for early/full firmware-console I/O on Alpha.
- Important symbols: singleton state `srmcons_singleton`, `srmcons_callback_lock`, timer-driven polling via `srmcons_receive_chars`, write path `srmcons_do_write`, console registration helpers `register_srm_console`/`unregister_srm_console`.
- Dependencies/integration: relies on SRM callbacks `callback_getc`, `callback_puts`, `callback_open_console`, `callback_close_console`; boot code in `setup.c` conditionally registers it before the normal console stack is up.
- Risks/study notes: receive path is polling/timer-based, not interrupt-driven; write path inserts `\r` before `\n` manually; console registration state is global and single-device only; lock ordering around callback access and tty port state is delicate.

## `sources/bpf-next/arch/alpha/kernel/sys_alcor.c`
- Machine-vector implementation for Alcor/XLT systems: IRQ controller, PCI IRQ routing, PCI init quirks, and reboot handling.
- Important symbols: `alcor_irq_type`, `alcor_device_interrupt`, `alcor_init_irq`, `alcor_map_irq`, `alcor_init_pci`, vectors `alcor_mv` and `xlt_mv`; uses GRU registers for mask/clear.
- Dependencies/integration: plugs into `alpha_mv` selection from `setup.c`; builds on CIA core helpers, ISA PIC/DMA init, common PCI swizzling, and optional SRM interrupt path override.
- Risks/study notes: PCI routing tables are hardcoded by IDSEL/pin; Alcor and XLT share most behavior, with XLT detection inferred from onboard TULIP presence; ISA interrupts require explicit GRU dismiss in addition to i8259 ack.

## `sources/bpf-next/arch/alpha/kernel/sys_cabriolet.c`
- Shared platform code for Cabriolet-family systems, covering EB66+/AlphaPC64/PC164/LX164 variants and their interrupt routing plus Super I/O/IDE quirks.
- Important symbols: `common_init_irq`, `pc164_*` interrupt wrappers, `eb66p_map_irq`, `cabriolet_map_irq`, `alphapc164_map_irq`, `cabriolet_enable_ide`, vectors `lx164_mv` and `pc164_mv`.
- Dependencies/integration: depends on CIA/PYXIS init helpers, `pc873xx` Super I/O support, `SMC93x_Init()`, SRM interrupt fallback, and common PCI swizzle.
- Risks/study notes: comments document that PC164 masking hardware is effectively broken, so interrupt recursion is avoided by manipulating `__min_ipl`; several map tables represent different board wirings in one file; IDE enablement is delegated to PC873xx probing and may fail independently of PCI init.

## `sources/bpf-next/arch/alpha/kernel/sys_dp264.c`
- Tsunami-family platform support for DP264, Monet, Webbrick, Clipper, and Shark: IRQ masking/affinity, SRM interrupt decoding, PCI routing tables, and per-board init hooks.
- Important symbols: `tsunami_update_irq_hw`, `dp264_irq_type`, `clipper_irq_type`, `dp264_device_interrupt`, `dp264_srm_device_interrupt`, `cpu_irq_affinity[]`, `dp264_map_irq`, `monet_map_irq`, `clipper_map_irq`, vectors `dp264_mv`, `monet_mv`, `webbrick_mv`, `clipper_mv`, `shark_mv`.
- Dependencies/integration: built on Tsunami CChip CSR access, SMP CPU masks, ISA bridge fixups, `SMC669_Init`, VGA/audio init helpers, and generic PCI hose data.
- Risks/study notes: IRQ numbers are derived from raw Tsunami DIR bits and differ across Clipper vs DP264; affinity handling only tracks four CPUs; SRM-reported vectors require non-obvious renumbering; board variants share a lot of code but differ in routing tables and init side effects.

## `sources/bpf-next/arch/alpha/kernel/sys_eiger.c`
- Eiger machine-vector code for Tsunami-based systems with a larger IRQ space and console-assigned PCI interrupts.
- Important symbols: `eiger_irq_type`, `eiger_device_interrupt`, `eiger_srm_device_interrupt`, `eiger_map_irq`, `eiger_swizzle`, vector `eiger_mv`.
- Dependencies/integration: uses Tsunami core init, ISA DMA/PIC setup, I/O ports `0x500/0x502/0x510+` for interrupt control, and PCI config `PCI_INTERRUPT_LINE` as firmware-provided truth.
- Risks/study notes: interrupt path distinguishes PCI vs ISA by probing a master interrupt register instead of trusting the PAL vector; swizzle logic depends on “backplane bridge count” bits from port `0x502`; PCI IRQ mapping trusts SRM values after subtracting `0x80`.

## `sources/bpf-next/arch/alpha/kernel/sys_marvel.c`
- Marvel/IO7 platform code: IRQ-controller setup for IO7 LSIs/MSIs, PCI IRQ/MSI mapping, error-routing setup, and local-PE interrupt redirection for SMP.
- Important symbols: `io7_device_interrupt`, `io7_get_irq_ctl`, `io7_enable_irq`, `init_io7_irqs`, `marvel_init_irq`, `marvel_map_irq`, `marvel_smp_callin`, vector `marvel_ev7_mv`.
- Dependencies/integration: depends on Marvel topology helpers (`marvel_find_io7`, `marvel_next_io7`), IO7 CSRs, PCI MSI capability parsing, error-handler registration, and EV7-specific MMU/IO macros.
- Risks/study notes: IRQ number space encodes both legacy/MSI vector and processing element (`PE`) ID; code directly parses MSI config space and logs MSI usage; SMP startup actively retargets local IO7 interrupts to the CPU at the same PE, so boot-time routing and post-callin routing differ.

## `sources/bpf-next/arch/alpha/kernel/sys_miata.c`
- Miata platform code: SRM interrupt decode workaround, Pyxis IRQ setup, complex PCI routing across built-in bridges, and board-specific PCI/init/reboot behavior.
- Important symbols: `miata_srm_device_interrupt`, `miata_init_irq`, `miata_map_irq`, `miata_swizzle`, `miata_init_pci`, `miata_kill_arch`, vector `miata_mv`.
- Dependencies/integration: uses Pyxis/CIA core helpers, `SMC669_Init(0)`, `es1888_init`, common ISA DMA/PIC setup, and optional SRM reset register.
- Risks/study notes: SRM vector handling is explicitly called a “grotty hack” because firmware reports PCI bits offset by 8; USB interrupt on the 82c693 is special-cased by peeking config byte `0x40`; routing behind built-in PCI bridges is encoded directly in the swizzle/map tables.

## `sources/bpf-next/arch/alpha/kernel/sys_mikasa.c`
- Mikasa-Primo machine support: simple external interrupt-mask register management and PCI slot-to-IRQ routing.
- Important symbols: `mikasa_irq_type`, `mikasa_device_interrupt`, `mikasa_init_irq`, `mikasa_map_irq`, vector `mikasa_primo_mv`; hardware mask register at port `0x536`.
- Dependencies/integration: plugs into CIA init, i8259/ISA DMA helpers, and optionally swaps to `srm_device_interrupt` when running under SRM.
- Risks/study notes: device interrupt code synthesizes a combined pending bitmap from custom summary ports plus PIC state; routing tables include non-device conditions like power-supply fail and temperature warning, but only PCI/SCSI lines are mapped into Linux IRQs here.

## `sources/bpf-next/arch/alpha/kernel/sys_nautilus.c`
- Nautilus platform support for Irongate-based systems: plain ISA IRQ setup, PCI memory-window sizing, power/restart control, and special machine-check handling.
- Important symbols: `nautilus_init_irq`, `nautilus_map_irq`, `nautilus_kill_arch`, `nautilus_machine_check`, `nautilus_init_pci`, vector `nautilus_mv`; resources `irongate_mem` and `busn_resource`.
- Dependencies/integration: uses PCI root-bus bridge APIs directly instead of generic `common_init_pci`, Irongate registers, SRM-aware reboot behavior, and resource-tree management with `request_resource`.
- Risks/study notes: PCI MEM aperture is computed late from bridge sizing and may reclaim RAM above the final window; AGP IRQ 5 on UP1500 is hardcoded as a firmware workaround; machine-check path treats certain system NMIs as recoverable DRAM/ALI error conditions and clears chipset registers directly.

## `sources/bpf-next/arch/alpha/kernel/sys_noritake.c`
- Noritake/Corelle/Alcor-Primo support: two-level custom IRQ summary handling, SRM vector correction, and PCI routing across a built-in bridge.
- Important symbols: `noritake_irq_type`, `noritake_device_interrupt`, `noritake_srm_device_interrupt`, `noritake_init_irq`, `noritake_map_irq`, `noritake_swizzle`, vector `noritake_primo_mv`.
- Dependencies/integration: uses CIA init, PIC/DMA helpers, direct I/O summary/mask ports `0x54a/0x54c`, and common PCI swizzle for non-built-in bridges.
- Risks/study notes: SRM interrupt numbering again needs manual adjustment (`irq + 1` for PCI space); map tables mix primary-bus and behind-the-built-in-bridge slots in one linear IDSEL space; 48 IRQs are exposed but only a subset are wired.

## `sources/bpf-next/arch/alpha/kernel/sys_rawhide.c`
- Rawhide support for multi-hose MCPCIA systems, with per-hose IRQ masks and SRM-specific vector normalization.
- Important symbols: `hose_irq_masks[]`, `cached_irq_masks[]`, `rawhide_irq_type`, `rawhide_srm_device_interrupt`, `rawhide_init_irq`, `rawhide_map_irq`, vector `rawhide_mv`.
- Dependencies/integration: relies on `mcpcia_init_hoses`, hose list from PCI setup, MCPCIA mask/request registers, i8259/ISA DMA init, and `COMMON_TABLE_LOOKUP` with hose-index offsetting.
- Risks/study notes: comments admit only the boot CPU handles interrupts; non-existent hoses are detected by zeroed cached masks; SRM vectors require hose-dependent renumbering and a special SCSI case; `kill_arch` is `NULL` here.

## `sources/bpf-next/arch/alpha/kernel/sys_ruffian.c`
- Ruffian platform implementation: custom PIC initialization, PIT-based timer/RTC replacement, PCI routing across a built-in bridge, and optional MILO-only RAM probing helpers.
- Important symbols: `ruffian_init_irq`, `ruffian_init_rtc`, `ruffian_map_irq`, `ruffian_swizzle`, vector `ruffian_mv`; conditional `ruffian_get_bank_size` under `BUILDING_FOR_MILO`.
- Dependencies/integration: uses Pyxis interrupt configuration, i8259 manual programming, `rtc_timer_interrupt` on IRQ0, CIA PCI init, and common ISA DMA helpers.
- Risks/study notes: unlike most Alpha boards here, timer interrupts come from PIT IRQ0 rather than RTC; interrupt mask setup excludes several platform-specific lines as “bogus”; built-in-bridge swizzle offsets child slots by `+10`, which is easy to miss.

## `sources/bpf-next/arch/alpha/kernel/sys_rx164.c`
- RX164 support for Polaris-based systems, with direct config-space IRQ mask access and a board-revision-sensitive PCI routing table.
- Important symbols: `rx164_irq_type`, `rx164_device_interrupt`, `rx164_init_irq`, `rx164_map_irq`, vector `rx164_mv`; mask/summary registers at dense-config offsets `0x74` and `0x84`.
- Dependencies/integration: uses Polaris core init, ISA no-IACK cascade helper `isa_no_iack_sc_device_interrupt`, common PCI swizzle, and generic PCI init.
- Risks/study notes: comments document different pass1/pass2 hardware routing, but live code uses only the pass2-style table and explicitly says revision detection is missing; interrupt 20 is reserved as ISA cascade; no reboot hook is provided.

## `sources/bpf-next/arch/alpha/kernel/sys_sable.c`
- Shared Sable/Lynx interrupt-swizzle infrastructure plus Sable-Gamma machine vector; translates between Linux IRQ numbers and nonstandard hardware mask bits/ack sequences.
- Important symbols: `irq_swizzle_t`, `sable_irq_swizzle`, `sable_lynx_irq_swizzle`, `sable_lynx_*` enable/disable/ack helpers, `sable_lynx_srm_device_interrupt`, `sable_map_irq`, vector `sable_gamma_mv`.
- Dependencies/integration: built on T2 core init, custom pseudo-PIC ports `0x534..0x53d`, common ISA DMA, and common PCI swizzle.
- Risks/study notes: Linux IRQ numbers are not hardware bit numbers; the `irq_to_mask` and `mask_to_irq` tables are the real ABI glue and worth studying first; SRM vectors correspond to mask bits, not Linux legacy IRQs, so the reverse table is essential.

## `sources/bpf-next/arch/alpha/kernel/sys_sx164.c`
- SX164 platform code: Pyxis/SRM IRQ setup, PCI slot routing, Super I/O init, and a PALcode workaround enabling PCA56 motion-video instructions.
- Important symbols: `sx164_init_irq`, `sx164_map_irq`, `sx164_init_pci`, `sx164_init_arch`, vector `sx164_mv`.
- Dependencies/integration: uses Pyxis/CIA helpers, `SMC669_Init(0)`, SRM interrupt init paths, `amask(AMASK_MAX)` and inline PAL/privileged instructions to patch CPU state on old SRM PALcode.
- Risks/study notes: `sx164_init_arch` is the unusual part here, reaching into PAL-reserved instruction flow based on `pal_revision`; IRQ setup differs depending on SRM vs non-SRM by using `init_srm_irqs` or `init_pyxis_irqs`; routing table is simple but tied to exact slot numbering (`J15/J17/J18/J19` comments).
