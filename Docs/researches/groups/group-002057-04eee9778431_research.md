## `sources/bpf-next/drivers/irqchip/irq-ath79-misc.c`
- Purpose: DT-initialized chained IRQ controller for Atheros AR71xx/AR724x/AR913x “MISC” interrupts, exposing 32 child IRQs behind one parent line.
- Important symbols: `ATH79_MISC_IRQ_COUNT`, `ATH79_MISC_PERF_IRQ`, exported `get_c0_perfcount_int()`, per-SoC init hooks `ar7100_misc_intc_of_init()` and `ar7240_misc_intc_of_init()`.
- Core flow: `ath79_misc_irq_handler()` reads status and enable, reports spurious parent interrupts when no bit is pending, then dispatches each set bit via `generic_handle_domain_irq()`. `misc_map()` binds children to `handle_level_irq`.
- HW behavior differences: AR7100 uses `irq_mask_ack = ar71xx_misc_irq_mask` while AR7240 provides real status clearing via `ar724x_misc_irq_ack()`. The shared `ath79_misc_irq_chip` is mutated at init time, so behavior depends on compatible string.
- Dependencies/integration: relies on OF mapping (`irq_of_parse_and_map`, `of_iomap`), linear irqdomain, and chained parent registration. Child chip data is the MMIO base.
- Risks/study notes: no cleanup on `irq_domain_create_linear()` failure path after `of_iomap`; status clearing semantics differ by SoC; direct `__raw_*` access means ordering is only handled by explicit readback flushes.

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic-common.c`
- Purpose: shared support code for legacy AT91 AIC and newer AIC5 drivers: type/priority encoding, OF translation, external-IRQ tagging, and RTC/RTT fixups.
- Important symbols: `aic_chip_data.ext_irqs` marks which lines permit low/falling triggers; `aic_common_set_type()` maps Linux trigger types onto `AT91_AIC_SRCTYPE_*`; `aic_common_set_priority()` edits SMR priority bits.
- Domain/config path: `aic_common_of_init()` maps controller registers, allocates one generic chip per 32 IRQs, initializes common chip hooks (`irq_eoi`, `irq_set_wake`, `irq_shutdown`), then tags external IRQs from `atmel,external-irqs`.
- Platform fixups: `aic_common_rtc_irq_fixup()` and `aic_common_rtt_irq_fixup()` proactively disable legacy RTC/RTT interrupt sources found in DT, driven by `of_machine_get_match_data()` through `aic_common_irq_fixup()`.
- Dependencies: generic-chip irqdomain framework, OF helpers, and the private header. `kzalloc_objs()` allocates one `aic_chip_data` per chip block.
- Risks/study notes: low/falling trigger support is explicitly rejected on non-external lines; fixups silently do nothing if compatible nodes or mappings are missing; callers must still populate controller-specific registers and handlers.

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic-common.h`
- Purpose: interface layer shared by `irq-atmel-aic.c` and `irq-atmel-aic5.c`.
- Exposed APIs: trigger programming (`aic_common_set_type`), priority programming (`aic_common_set_priority`), OF IRQ translation (`aic_common_irq_domain_xlate`), shared domain creation (`aic_common_of_init`), and RTC/RTT fixups.
- Integration role: keeps the per-controller `.c` files focused on register layout and runtime behavior while centralizing DT parsing and policy checks.
- Study notes: header is intentionally thin; all meaningful semantics live in the common implementation file.

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic.c`
- Purpose: driver for the original 32-line AT91 AIC, built on the common Atmel AIC helpers.
- Important symbols: register offsets like `AT91_AIC_IVR`, `AT91_AIC_ISR`, `AT91_AIC_EOICR`; singleton `aic_domain`; top-level handler `aic_handle()`.
- Core flow: IRQ entry reads IVR/ISR, EOIs spurious cases, otherwise dispatches `irqnr` into the domain. `aic_hw_init()` drains EOIs, programs spurious vector, disables/clears all lines, and initializes service vectors.
- Configuration: `aic_irq_domain_xlate()` reuses common translation but also writes per-IRQ priority from the DT third cell into `AT91_AIC_SMR`. `aic_set_type()` updates sense bits in the same register.
- PM hooks: optional suspend/resume/shutdown switch between `mask_cache` and `wake_active`, using generic-chip bookkeeping.
- Integration: `aic_of_init()` calls `aic_common_of_init()`, fills generic-chip register hooks, then installs the architecture-wide IRQ entry via `set_handle_irq()`. SoC-specific fixups are selected from `aic_irq_fixups`.
- Risks/study notes: singleton `aic_domain` rejects multiple instances; DT IRQ spec must carry 3 cells because priority is consumed here; comments reference “Enable interrupt on AIC5” in `aic_retrigger()`, likely copied text rather than behavior.

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic5.c`
- Purpose: driver for the newer AT91 AIC5 controller, supporting up to 128 IRQs with a selector-based register interface.
- Important symbols: `AT91_AIC5_SSR` selects the target interrupt before reading/writing `SMR`, `SVR`, enable/disable, clear, etc.; singleton `aic5_domain`; optional global `smr_cache` for PM restore.
- Core flow: `aic5_handle()` reads `IVR`/`ISR`, EOIs spurious cases, otherwise dispatches one IRQ. Mask/unmask/retrigger/set_type all first program `SSR` because AIC5 multiplexes per-IRQ registers through a selector.
- Domain/config: `aic5_irq_domain_xlate()` uses common 3-cell parsing and writes the DT priority into `AT91_AIC5_SMR`. `aic5_of_init()` parameterizes instance size by SoC-specific `nirqs`.
- PM behavior: suspend/resume optionally save every `SMR`, then replay `SPU/SVR/SMR` and enabled-state on resume. Shutdown disables and clears every interrupt per chip block.
- Integration: per-compatible init wrappers set fixed IRQ counts (`77`, `48`, `68`, `50`, `70`) and register through `IRQCHIP_DECLARE`. SoC fixup tables reuse RTC/RTT fixups from the common file.
- Risks/study notes: the controller shares registers across 32-IRQ generic-chip slices, so all operations lock the first chip’s spinlock; `smr_cache` is only allocated for `sama5d2`, so resume has two different restore paths.

## `sources/bpf-next/drivers/irqchip/irq-bcm2712-mip.c`
- Purpose: Broadcom BCM2712 MIP MSI-X interrupt controller driver that sits between devices and a parent interrupt domain, allocating MSI hwirqs from a bitmap and forwarding them to the parent GIC domain.
- Important symbols: `struct mip_priv` stores MMIO base, MSI address/data parameters, bitmap allocator state, parent domain, and DT-derived `msi_base`, `num_msis`, `msi_offset`.
- MSI flow: `mip_middle_domain_alloc()` reserves a power-of-two-aligned region via `bitmap_find_free_region()`, allocates parent IRQs with an `irq_fwspec`, forces parent trigger type to rising edge, then attaches `mip_middle_irq_chip` and MSI message composition.
- DT/config: `mip_parse_dt()` reads optional `brcm,msi-offset`, parses `msi-ranges` for parent SPI base and count, and reads the second `reg` entry as the MSI target address used in `mip_compose_msi_msg()`.
- Integration: `msi_create_parent_irq_domain()` creates the MSI parent domain with `mip_msi_parent_ops`; `mip_init_domains()` also programs host/VPU mask/config registers to leave host MSIs unmasked and edge-triggered.
- Risks/study notes: allocator assumes `nr_irqs` is compatible with `ilog2(nr_irqs)` region semantics; cleanup is manual and local only; correctness depends heavily on DT `msi-ranges` layout and a valid parent irqdomain.

## `sources/bpf-next/drivers/irqchip/irq-bcm2835.c`
- Purpose: root or cascaded IRQ controller for BCM2835/2836 ARMCTRL, with special handling for banked pending registers and “shortcut” bank-0 summary bits.
- Important symbols: `MAKE_HWIRQ`, bank/shortcut masks, `shortcuts[]`, and singleton `intc`.
- Core flow: `get_next_armctrl_hwirq()` decodes pending state in bank 0 first, honoring shortcut quirks before falling back to bank 1/2 summary bits. Root and chained handlers loop until no more hwirqs remain.
- Domain/config: `armctrl_xlate()` expects `<bank irq>` DT cells; `armctrl_of_init()` maps registers, creates one linear domain large enough for encoded `(bank,bit)` hwirqs, installs `armctrl_chip`, and disables any bootloader-left enabled IRQs/FIQ.
- Integration role: on BCM2835 it becomes the architecture root handler via `set_handle_irq`; on BCM2836 it is itself chained under a parent interrupt.
- Risks/study notes: comments document three hardware quirks that drive the unusual dispatch order; no explicit ack path because child devices are expected to clear sources; shortcut lines cannot be masked through bank 0 even though they appear there.

## `sources/bpf-next/drivers/irqchip/irq-bcm2836.c`
- Purpose: BCM2836 local interrupt controller driver for per-CPU timers, PMU, GPU-fast interrupt, mailbox/IPI delivery, and local timer frequency setup.
- Important symbols: `bcm2836_map()` assigns different `irq_chip`s by hwirq type; `intc.base` and `intc.domain`; SMP-only `ipi_domain`.
- Core flow: root handler reads `LOCAL_IRQ_PENDING0 + 4*cpu` and dispatches the first set local interrupt. Timer and PMU chips mask/unmask by writing CPU-local routing/control registers.
- SMP/IPI path: mailbox0 local IRQ is mapped as a chained interrupt, `bcm2836_arm_irqchip_handle_ipi()` clears and dispatches mailbox bits through a separate IPI domain, and `set_smp_ipi_range()` publishes the 32 mailbox bits as Linux IPIs.
- Integration: `bcm2836_arm_irqchip_l1_intc_of_init()` maps local registers, fixes timer frequency scaling, creates a wired domain up to `LAST_IRQ`, runs SMP init, then installs the top-level handler.
- Risks/study notes: GPU chip mask/unmask are empty, so policy is effectively handled elsewhere; only the first pending local IRQ is handled per entry; effective affinity handling in the PMU/timer path is entirely per-CPU and not generic-balanced.

## `sources/bpf-next/drivers/irqchip/irq-bcm6345-l1.c`
- Purpose: Broadcom BCM6345-style SMP-aware level-1 interrupt controller with per-CPU enable/status register banks and software-managed affinity.
- Important symbols: `bcm6345_l1_chip` holds CPU instances, word count, cpumask, and a global lock; `bcm6345_l1_cpu` keeps per-CPU mapped registers and `enable_cache`.
- Core flow: chained handler scans each word’s `status & enable` and dispatches child IRQs. Mask/unmask update `enable_cache` and rewrite the CPU-specific enable register selected by `cpu_for_irq()`.
- Affinity: `bcm6345_l1_set_affinity()` migrates an IRQ between CPUs by masking on the old CPU, updating affinity, then unmasking on the new CPU if it had been enabled.
- DT/integration: each CPU gets a separate `reg` and parent IRQ index via `bcm6345_l1_init_one()`. The main init probes all possible CPUs, builds a domain sized to `n_words * 32`, and maps children as `handle_percpu_irq` with single-target semantics.
- Risks/study notes: initialization can partially succeed on some CPUs and continue; missing cleanup paths for `request_mem_region()` reservations; semantics assume one CPU target at a time even though parent interrupts are chained per CPU.

## `sources/bpf-next/drivers/irqchip/irq-bcm7038-l1.c`
- Purpose: Broadcom STB 7038-style L1/L2 interrupt controller supporting multiple 32-bit words, optional SMP affinity on MIPS, forward-masked lines, and suspend/wake handling.
- Important symbols: `irq_fwd_mask[]` blocks Linux ownership of forwarded lines; `affinity[]` stores chosen CPU per hwirq; `wake_mask[]` and a global syscore list support suspend.
- Core flow: chained handler reads `status & ~mask_cache` per word under lock and dispatches set bits. Mask/unmask operate via separate mask-set/mask-clear registers and per-CPU `mask_cache`.
- Affinity and wake: on SMP MIPS, `bcm7038_l1_set_affinity()` migrates an IRQ’s mask state between CPU banks. Under `CONFIG_PM_SLEEP`, wake masks are stored separately and restored using `syscore_ops` because this driver does not use generic-chip suspend hooks.
- DT/config: `brcm,int-fwd-mask` marks lines that remain forwarded, and such lines are rejected in `bcm7038_l1_map()`. Each CPU uses a separate MMIO window and parent IRQ.
- Risks/study notes: suspend/resume hack via global list is intentional technical debt; mapping rejects forwarded IRQs with `-EPERM`; partial per-CPU init is tolerated after CPU0 but requires careful reasoning about available interrupt delivery CPUs.

## `sources/bpf-next/drivers/irqchip/irq-bcm7120-l2.c`
- Purpose: Broadcom BCM7120/3380-style L2 interrupt controller driver built on generic chips, supporting one or more parent IRQs and different register layouts.
- Important symbols: `bcm7120_l2_intc_data` stores per-word register bases/offsets, forward masks, wake capability, and per-parent `bcm7120_l1_intc_data` mapping masks.
- Core flow: each parent IRQ is chained to `bcm7120_l2_intc_irq_handle()`, which scans all words and masks visible status through both generic-chip `mask_cache` and the parent-specific `irq_map_mask[]` so shared handlers only dispatch their assigned subset.
- Layout support: `bcm7120_l2_intc_iomap_7120()` handles a packed single-window layout and requires a valid `brcm,int-map-mask`; `..._3380()` handles separate enable/status windows per word.
- Integration: allocates a linear domain and one generic chip per word, programs mask register offsets, applies optional `brcm,int-fwd-mask`, and wires suspend/resume through `gc->suspend`/`gc->resume`.
- Risks/study notes: probe uses several DT properties with strict sizes; cleanup unwinds MMIO mappings but not parent chained state explicitly; wake semantics depend on `gc->wake_active` maintained by generic-chip helpers.

## `sources/bpf-next/drivers/irqchip/irq-brcmstb-l2.c`
- Purpose: generic Broadcom STB level-2 controller for either latched edge-triggered or level-triggered variants, parameterized by register offsets and flow handler choice.
- Important symbols: `brcmstb_intc_init_params` encapsulates register layout; `brcmstb_l2_intc_data` tracks the single generic chip, status/mask offsets, wake capability, and saved mask.
- Core flow: chained handler computes `status & ~mask_status`, handles bad-parent cases when zero, dispatches each bit, and issues a write barrier before exiting so device clears are visible before parent ack.
- PM behavior: suspend/shutdown optionally save the current mask and program only `wake_active` lines; resume may ack stale edge interrupts then restore the saved mask through enable/disable registers.
- Integration: probe disables all interrupts, optionally clears retained wakeup status, creates a 32-line generic-chip domain, wires parent chaining, and conditionally enables parent wake.
- Risks/study notes: edge and level variants share most code, so register definitions in `init_params` are critical; bad-parent handling takes `desc->lock` directly; only 32 child lines are supported.

## `sources/bpf-next/drivers/irqchip/irq-clps711x.c`
- Purpose: legacy CLPS711X interrupt controller driver using a legacy irqdomain and fixed SoC-specific IRQ metadata table.
- Important symbols: `clps711x_irqs[]` describes which hwirqs exist, whether they are FIQ-only, and which EOI register clears them; singleton `clps711x_intc`.
- Core flow: root handler repeatedly checks masked pending bits in status banks 0 and 1, dispatching the highest set bit (`fls`) from each. Mask/unmask update 16-bit bank mask registers; `clps711x_intc_eoi()` writes zero to the IRQ’s dedicated EOI address.
- Mapping policy: `clps711x_intc_irq_map()` chooses `handle_bad_irq` for FIQ-designated lines, `handle_fasteoi_irq` when an EOI register exists, otherwise level handling. It also clears pending state during mapping.
- Integration: `_clps711x_intc_init()` maps MMIO, masks all interrupts, allocates descriptors explicitly, creates a legacy domain, sets it as default, and installs the root handler.
- Risks/study notes: driver hardcodes descriptor allocation starting at Linux IRQ 0; only the first two status banks are scanned in the handler even though three status/mask windows are stored; FIQ support is intentionally excluded from normal IRQ dispatch.

## `sources/bpf-next/drivers/irqchip/irq-crossbar.c`
- Purpose: TI IRQ crossbar allocator that dynamically routes many source interrupts onto a smaller set of GIC SPIs.
- Important symbols: `crossbar_device` holds `irq_map`, register offsets, maximum sources/IRQs, and a width-specific register write callback. Special map states are `IRQ_FREE`, `IRQ_RESERVED`, and `IRQ_SKIP`.
- Allocation flow: `crossbar_domain_alloc()` validates a GIC-style fwspec, then for each requested source finds a free crossbar output, allocates the parent SPI in the GIC domain, writes the selected source into hardware, and exposes `crossbar_chip` as a hierarchical child.
- DT/config: requires `ti,max-crossbar-sources`, `ti,max-irqs`, `ti,reg-size`; optional `ti,irqs-reserved`, `ti,irqs-skip`, and `ti,irqs-safe-map`. Register offsets are computed nonlinearly because reserved outputs occupy no register slot.
- Integration: initialized only with a parent irqdomain present, then creates a hierarchical domain over that parent.
- Risks/study notes: `crossbar_domain_free()` resets hardware to `safe_map` immediately without refcounting shared users; allocator searches outputs from high to low; global singleton `cb` means only one crossbar instance is supported here.

## `sources/bpf-next/drivers/irqchip/irq-csky-apb-intc.c`
- Purpose: C-SKY APB interrupt controller support for three related layouts: GX6605S 64-IRQ, simple C-SKY 64-IRQ, and dual APB 128-IRQ.
- Important symbols: shared `root_domain`, `reg_base`, `nr_irq`; register programming helpers `ck_set_gc()`, `build_channel_val()`, `setup_irq_channel()`.
- Core flow: common init creates a root linear domain with generic chips. Architecture handlers (`gx_irq_handler`, `ck_irq_handler`) repeatedly read pending registers and dispatch the highest set bit until quiescent.
- Configuration differences: GX variant uses separate enable and mask registers plus reversed channel magic `0x03020100`; CK variant enables the controller through `CK_INTC_ICR` and uses magic `0x00010203`; dual mode extends handling to a second 64-line bank at `CK_INTC_DUAL_BASE`.
- Pulse support: if DT sets `csky,support-pulse-signal`, unmasking switches to `irq_ck_mask_set_bit()`, which also clears the latched interrupt flag register (`mask - 8`) to support pulse-triggered lines.
- Risks/study notes: global `nr_irq` is mutated before dual init, so instances are not independent; handler order services high-numbered groups first; domain is root-only and rejects a parent controller.

## `sources/bpf-next/drivers/irqchip/irq-csky-mpintc.c`
- Purpose: multi-processor C-SKY interrupt controller with local per-CPU interrupt blocks, shared global routing registers, trigger configuration, and SMP IPI support.
- Important symbols: `INTCG_base`, per-CPU `intcl_reg`, `__trigger[]` trigger cache, fixed `IPI_IRQ = 15`, `COMM_IRQ_BASE = 32`.
- Core flow: root handler dispatches the IRQ number currently reported in `INTCL_RDYIR`. Mask/unmask/eoi operate on the current CPU’s local block; unmask also writes cached trigger mode into either local or global config space via `setup_trigger()`.
- Trigger/affinity: `csky_mpintc_set_type()` stores one of four 2-bit trigger encodings. For shared IRQs (`>= COMM_IRQ_BASE`), `csky_irq_set_affinity()` writes a CPU route or broadcast route into `INTCG_CIDSTR`.
- Domain mapping: local IRQs become per-CPU devid IRQs; shared IRQs use `handle_fasteoi_irq`. Translation accepts 1-cell or 2-cell specs, defaulting missing type to level-high.
- SMP integration: `csky_mpintc_send_ipi()` writes mailbox-style signal values; init creates a Linux mapping for `IPI_IRQ` and hands it to `set_send_ipi()`.
- Risks/study notes: `irq_data_update_effective_affinity()` is given `cpumask_of(cpu)` after bit 31 may be ORed into `cpu`, which deserves scrutiny; driver maps controller base from a CPU control register rather than DT `reg`.

## `sources/bpf-next/drivers/irqchip/irq-davinci-cp-intc.c`
- Purpose: TI DaVinci Common Platform Interrupt Controller driver, acting as a root interrupt controller with programmable polarity/type and channel mapping.
- Important symbols: register offsets for system enable/status, host enable, priority index, per-source polarity/type, and channel map; singleton `davinci_cp_intc_irq_domain`.
- Core flow: root handler reads `DAVINCI_CP_INTC_PRIO_IDX`; if the “NONE” bit is clear it dispatches the 10-bit IRQ number through the domain. Masking temporarily disables host interrupt 1 while clearing a source enable bit.
- Initialization: `davinci_cp_intc_do_init()` requests and maps MMIO, disables all hosts and system interrupts, clears pending state, defaults all channels to priority/channel 7, allocates a legacy domain, and then globally enables interrupt delivery.
- Configuration: `davinci_cp_intc_set_irq_type()` edits per-word polarity and edge/level registers based on Linux trigger type.
- Risks/study notes: handler treats all mapped lines as edge IRQs (`handle_edge_irq` in map) regardless of later type programming; explicit `irq_alloc_descs()`/legacy domain means old-style static IRQ number management.

## `sources/bpf-next/drivers/irqchip/irq-digicolor.c`
- Purpose: Conexant Digicolor 64-line interrupt controller using two 32-bit banks and generic-chip helpers.
- Important symbols: register pairs for enable, status, and clear in low and xlow banks; singleton `digicolor_irq_domain`.
- Core flow: root handler loops forever, checking low-bank status first, then high-bank status, dispatching the first set bit found each iteration. Generic-chip instances handle ack/mask/unmask per bank.
- Integration: init maps controller MMIO, disables all interrupts, configures an external syscon (`UC_IRQ_CONTROL`) to select channel 1 regular IRQ mode, creates a linear generic-chip domain, then installs the root handler.
- Dependencies: relies on `syscon` phandle and `regmap` in addition to OF MMIO mapping.
- Risks/study notes: no explicit cleanup on failures after MMIO mapping; handler prefers low bank and handles one IRQ per iteration; syscon programming is mandatory for correct upstream routing.

## `sources/bpf-next/drivers/irqchip/irq-dw-apb-ictl.c`
- Purpose: Synopsys DesignWare APB interrupt controller driver usable either as a root controller or as a cascaded child.
- Important symbols: enable/mask/final-status register offsets, global `dw_apb_ictl_irq_domain`, and custom alloc ops when root.
- Probe logic: driver detects supported IRQ count by writing all ones into enable registers and reading back which bits exist; then it creates a linear domain sized to that synthesized width.
- Dispatch: both root and chained handlers iterate through 32-bit generic-chip slices, read `APB_INT_FINALSTATUS_L`, and dispatch set bits. Cascaded mode adds `gc->irq_base` to the bit number.
- Generic-chip setup: each slice points at its local MMIO window (`APB_INT_BASE_OFFSET` apart), uses mask-set semantics for masking, and optionally restores state on resume by rewriting enable and mask.
- Risks/study notes: root mode uses a custom domain allocator that simply maps generic chips; the handler reads only the low final-status offset from each slice because each `gc->reg_base` is pre-offset; resource reservation is manual and must be released on failure.

## `sources/bpf-next/drivers/irqchip/irq-econet-en751221.c`
- Purpose: EcoNet EN751221 interrupt controller with special support for per-CPU interrupts via “shadow” IRQ numbers that mask VPE1 independently.
- Important symbols: fixed `IRQ_COUNT = 40`, `interrupt_shadows[]` encoding `NOT_PERCPU`/`IS_SHADOW`/shadow index, and MMIO registers for mask/pending on two 32-bit banks.
- Core flow: parent chained handler reads both pending registers and dispatches all set bits via `econet_intc_handle_pending()`. Child chip mask/unmask routes through `econet_chmask()`, which redirects VPE1 operations to the configured shadow IRQ.
- DT/config: `econet,shadow-interrupts` is parsed as `<target shadow>` pairs and validated for range/conflicts. Shadow IRQs themselves are not mappable into Linux.
- Mapping policy: non-per-CPU lines use `handle_level_irq`; lines with shadows are mapped as `handle_percpu_devid_irq` and marked percpu devid.
- Risks/study notes: comments assume a 2-VPE system and that `smp_processor_id()` never exceeds 1; shadow semantics are critical and only enforced by DT validation; writes are done under a raw spinlock with IRQs expected disabled by callers.

## `sources/bpf-next/drivers/irqchip/irq-ftintc010.c`
- Purpose: Faraday FTINTC010/Gemini/Moxa interrupt controller driver for a 32-line root controller with programmable edge/level and polarity.
- Important symbols: `struct ft010_irq_data` carrying MMIO base, domain, and chip; static singleton `firq`.
- Core flow: root handler loops on `FT010_IRQ_STATUS`, dispatching the first set bit each time. Mask/unmask toggle bits in `FT010_IRQ_MASK`; ack writes a single-bit clear.
- Trigger programming: `ft010_irq_set_type()` edits MODE and POLARITY registers and switches the installed Linux flow handler between `handle_level_irq`, `handle_edge_irq`, or `handle_bad_irq`.
- Integration: init disables IRQ and FIQ masks, creates a simple domain, enables CPU idle polling workaround, and installs the architecture root handler.
- Risks/study notes: domain creation return value is not checked before `set_handle_irq`; the driver uses a single static instance; IRQs start mapped with `handle_bad_irq`, so consumers must program type before use.

## `sources/bpf-next/drivers/irqchip/irq-gic-common.c`
- Purpose: shared helper code for ARM GIC implementations, covering quirk enablement, trigger configuration, and distributor/CPU interface bulk initialization.
- Important symbols: `struct gic_quirk` consumers drive `gic_enable_of_quirks()` and `gic_enable_quirks()`; `irq_controller_lock` serializes shared config register writes.
- Core helpers: `gic_configure_irq()` rewrites the 2-bit trigger field for one interrupt and verifies the write stuck; `gic_dist_config()` initializes SPIs to active-low level and default priority, then deactivates/disables them; `gic_cpu_config()` does the same for SGIs/PPIs.
- Integration role: these routines are support infrastructure used by larger GIC drivers rather than a standalone controller.
- Risks/study notes: failed writeback is treated as non-fatal for some cases by caller policy, but the helper just returns `-EINVAL`; quirk enablement only logs when the quirk callback returns true.

## `sources/bpf-next/drivers/irqchip/irq-gic-common.h`
- Purpose: declarations and shared constants for GIC support code.
- Important symbols: `struct gic_quirk`, prototypes for quirk/config helpers, and redistributor flag macros like `RDIST_FLAGS_PROPBASE_NEEDS_FLUSHING`.
- Integration role: couples generic GIC support code with controller-specific implementations and MSI helpers.
- Study notes: the header exposes only low-level shared primitives; it does not define controller state itself.

## `sources/bpf-next/drivers/irqchip/irq-gic-its-msi-parent.c`
- Purpose: MSI parent-domain glue for GIC ITS, specializing MSI allocation prep for PCI and platform MSI on GICv3 and GICv5 ITS implementations.
- Important symbols: `gic_v3_its_msi_parent_ops`, `gic_v5_its_msi_parent_ops`, ITS frame address translation helpers, and per-bus `msi_prepare` callbacks.
- PCI path: `its_pci_msi_prepare()` accounts for DMA aliasing bridges, proxy devices, and DevID derivation; `its_v5_pci_msi_prepare()` also resolves a translate-frame physical address and stores it in `scratchpad[1]`.
- Platform-MSI path: `its_pmsi_prepare()` / `its_v5_pmsi_prepare()` derive DeviceID from OF `msi-parent` or `msi-map` / ACPI IORT and allocate at least 32 or power-of-two vectors depending on ITS generation.
- Integration: `its_init_dev_msi_info()` and `its_v5_init_dev_msi_info()` wrap `msi_lib_init_dev_msi_info()` then swap in ITS-specific prepare/teardown callbacks based on `bus_token`.
- Risks/study notes: behavior depends on MSI framework internals and parent domain ops existing; several FIXME comments note that domain sizing should ideally move to a later post-creation hook.

## `sources/bpf-next/drivers/irqchip/irq-gic-its-msi-parent.h`
- Purpose: exports the two ITS MSI parent-op descriptors.
- Integration role: allows GIC ITS implementation files to reference standardized v3/v5 MSI parent behavior without duplicating logic.
- Study notes: intentionally minimal API surface.

## `sources/bpf-next/drivers/irqchip/irq-gic-pm.c`
- Purpose: runtime-PM wrapper for a child GIC instance, used here for NVIDIA Tegra210 AGIC.
- Important symbols: `gic_chip_pm` bundles restored `gic_chip_data`, required clocks, and PM callbacks; `gic400_data` defines the single `"clk"` dependency.
- Core flow: runtime resume enables clocks and, after the first initialization pass, restores distributor and CPU interface state with `gic_dist_restore()` and `gic_cpu_restore()`. Suspend saves state then disables clocks.
- Probe path: parses parent IRQ, acquires clocks, runtime-resumes the device, calls `gic_of_init_child()` to build the actual GIC, then drops the runtime PM ref.
- Integration: implemented as a builtin platform driver matched on `"nvidia,tegra210-agic"`; system sleep delegates to runtime PM force suspend/resume.
- Risks/study notes: the first resume intentionally skips restore because `chip_data` is still `NULL`; error unwinding disposes the parent IRQ mapping manually.

## `sources/bpf-next/drivers/irqchip/irq-gic-realview.c`
- Purpose: RealView-specific wrapper around standard GIC init that first reprograms a syscon/PLD register so the board exposes the GIC in “NEW mode”.
- Important symbols: `syscon_pldset_of_match[]` selects the correct PLD control register offset for several RealView syscon variants; lock register and interrupt mode bit definitions.
- Core flow: finds a matching syscon node, unlocks the system register block, writes `PLD_INTMODE_NEW_NO_DCC`, relocks, logs success, then falls through to `gic_of_init()`.
- Integration: registered for `"arm,tc11mp-gic"` and `"arm,eb11mp-gic"` compatibles.
- Risks/study notes: init hard-fails if the syscon is unavailable; this file is purely a board quirk layer and does not implement IRQ delivery itself.

## `sources/bpf-next/drivers/irqchip/irq-gic-v2m.c`
- Purpose: ARM GICv2m MSI/MSI-X support, managing one or more MSI frame windows and exposing them as an MSI parent domain over the main GIC.
- Important symbols: `struct v2m_data` stores MSI frame resource, SPI range, bitmap allocator, and implementation quirks; global `v2m_nodes` list tracks all frames.
- Allocation flow: `gicv2m_irq_domain_alloc()` finds a contiguous free region in any frame bitmap, prepares IOMMU MSI translation, allocates corresponding parent GIC IRQs, and binds them to `gicv2m_irq_chip`, whose MSI message composition may depend on quirks.
- Quirks: `GICV2M_NEEDS_SPI_OFFSET` handles X-Gene and Broadcom NS2 data-field oddities; `GICV2M_GRAVITON_ADDRESS_ONLY` uses address-only encoding for Amazon Graviton and disables multi-MSI support.
- Discovery/integration: supports both DT child nodes (`arm,gic-v2m-frame`) and ACPI MADT generic MSI frames, then creates one MSI parent domain with `msi_create_parent_irq_domain()`.
- Risks/study notes: teardown must unwind global frame state on errors; SPI validity checks are strict; DT/ACPI can override frame `MSI_TYPER`, but Graviton requires explicit override because its register is unusable.

## `sources/bpf-next/drivers/irqchip/irq-gic-v3-its-fsl-mc-msi.c`
- Purpose: creates an MSI domain for NXP/Freescale Management Complex (fsl-mc) devices on top of an existing GIC ITS domain.
- Important symbols: `its_msi_irq_chip`, `its_fsl_mc_msi_prepare()`, and static `its_fsl_mc_msi_domain_info`.
- MSI prepare logic: only DPRC objects are valid; the code derives an ITS DeviceID from the MC device ICID using OF `of_msi_xlate()` or ACPI IORT, stores it in `info->scratchpad[0]`, and requests at least 32 power-of-two vectors from the parent ITS domain.
- Integration: `its_fsl_mc_msi_init_one()` locates an existing ITS nexus domain for a fwnode and creates an fsl-mc MSI domain over it. Early init scans both OF ITS nodes and ACPI MADT ITS entries.
- Dependencies: uses fsl-mc bus helpers, MSI core, OF/ACPI ITS discovery, and assumes the parent ITS domain already exposes MSI domain info.
- Risks/study notes: initialization is best-effort and logs rather than aborting global boot; only DPRC devices are accepted, so other MC object types cannot source MSIs through this path.
