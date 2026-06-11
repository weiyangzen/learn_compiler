## `sources/bpf-next/arch/arm/nwfpe/softfloat.c`
Purpose: large in-kernel SoftFloat v2 implementation for ARM NWFPE, providing IEEE-style conversions, arithmetic, rounding, NaN handling, comparisons, and optional `floatx80` extended precision.

Important symbols/configuration: core helpers like `roundAndPackInt32`, `roundAndPackFloat32/64`, `normalize*Subnormal`, `packFloat32/64/x80`; public API families `int32_to_*`, `float32_*`, `float64_*`, and `floatx80_*` under `#ifdef FLOATX80`. Rounding behavior is driven by `struct roundingData`, `float_detect_tininess`, and exception flag bits.

Dependencies: `asm/div64.h` for `do_div`; `fpa11.h` for types/state; `softfloat-macros` for multiword helpers (`shift*Jamming`, `mul64To128`, `estimateDiv128To64`, `estimateSqrt32`, etc.); `softfloat-specialize` for NaN policy, exception behavior, and target-specific details.

Integration role: this is the software FP execution engine backing ARM FPA emulation paths, not generic libm-like code. It exports ABI-relevant float conversion/operation routines expected by NWFPE code and mirrors IEEE edge-case behavior in software.

Risks: very old imported code with kernel-local edits; several APIs mix `roundData->exception |= ...` with direct `float_raise(...)`, so exception propagation paths differ. Visible suspicious check: `float32_to_int32()` tests `aExp == 0x7FF` even though `extractFloat32Exp()` returns 8-bit single-precision exponents (`0xFF` max), which looks like a latent NaN-handling bug. The unsigned conversion helpers still return `int32`, so saturation/sign behavior is non-obvious.

Study notes: the file is structured by precision and operation type. Read the helper pack/normalize/round routines first, then one arithmetic family (`add/sub/mul/div/rem/sqrt`) for `float32`, then compare the near-identical `float64`/`floatx80` variants.

## `sources/bpf-next/arch/arm/nwfpe/softfloat.h`
Purpose: public interface and configuration header for the NWFPE SoftFloat implementation.

Important symbols/configuration: `FLOATX80` is enabled by `CONFIG_FPE_NWFPE_XP`; typedefs `float32`, `float64`, packed/aligned `floatx80`; rounding mode enums; tininess mode enum; exception flag enum reordered to match FPA11 bit layout, not the original SoftFloat ordering.

Dependencies: relies on kernel integer typedefs and on types/macros like `flag`, `bits32`, `bits64`, `int32`, `struct roundingData` coming from surrounding NWFPE headers.

Integration role: declares the callable software-FP ABI, plus inline helpers such as `extractFloat32Sign`, `float32_eq_nocheck`, `extractFloat64Sign`, and unsigned conversion prototypes consumed elsewhere in the emulator stack.

Risks: `floatx80` layout is ABI-sensitive and endian-conditional; the packed struct plus explicit padding means callers must match this exact representation. Comparison functions return `char`, not `bool`. The header exposes both exception-bit semantics and helper inlines, so any mismatch with `softfloat.c` is high impact.

Study notes: the exception enum comment explains a key local divergence from upstream SoftFloat. The `_nocheck` helpers intentionally skip NaN validation and are only safe when callers already filtered NaNs.

## `sources/bpf-next/arch/arm/plat-orion/Makefile`
Purpose: build rules for legacy Marvell Orion ARM platform support.

Important symbols/configuration: `ccflags-y := -I$(src)/include` injects the platform-local include directory; `obj-$(CONFIG_PLAT_ORION_LEGACY)` pulls in `irq.o pcie.o time.o common.o mpp.o`; `orion-gpio-$(CONFIG_GPIOLIB) += gpio.o` makes GPIO support conditional on gpiolib.

Dependencies: Kbuild config symbols `CONFIG_PLAT_ORION_LEGACY` and `CONFIG_GPIOLIB`.

Integration role: defines the compilation unit boundary for the shared Orion platform layer used by multiple machine directories.

Risks: `gpio.o` disappears entirely without `CONFIG_GPIOLIB`, so any code assuming Orion GPIO helpers exist must already be config-gated.

Study notes: this file tells you the platform subset’s effective implementation surface: clocks/devices (`common.c`), GPIO/IRQ glue, PCIe, MPP, and timer support.

## `sources/bpf-next/arch/arm/plat-orion/common.c`
Purpose: central board-support helper library that instantiates common Orion platform devices and clock lookups.

Important symbols/configuration: `orion_clkdev_add/init`; reusable `fill_resources` and `fill_resources_irq`; per-device init entry points for UART0-3, RTC, GE00/01/10/11 ethernet, I2C, SPI, XOR0/1 DMA, EHCI0/1/2, SATA, and crypto.

Dependencies: Linux platform-device framework, serial8250 data structures, clk/clkdev, mv643xx ethernet/i2c, XOR DMA pdata, EHCI Orion pdata, SATA pdata, DMA masks, and the exported names/macros from those subsystems.

Integration role: machine-specific init code can call these helpers with MMIO bases/IRQs/clock handles instead of open-coding platform-device setup. The file effectively standardizes Orion peripheral registration.

Risks: uses many static singleton `platform_device`/resource objects, so helpers are one-shot initializers, not reusable constructors. Several resources use `end = start + size` or pass `size - 1` inconsistently via `fill_resources*`, so callers must know whether `size` means span or last offset. `uart_get_clk_rate()` enables clocks but never disables them, presumably intentionally for always-on UARTs.

Study notes: `ge_complete()` shows the shared-device pattern used by mv643xx Ethernet. Compare the four GE init functions to understand how SoC variants share IP blocks but differ in MDIO/IRQ wiring.

## `sources/bpf-next/arch/arm/plat-orion/gpio.c`
Purpose: Orion GPIO controller driver plus chained IRQ handling and Orion-specific LED blink support.

Important symbols/configuration: `struct orion_gpio_chip`; register offset helpers; gpiolib ops (`orion_gpio_request`, `direction_input/output`, `get`, `set`, `to_irq`); platform APIs `orion_gpio_set_unused`, `orion_gpio_set_valid`, `orion_gpio_set_blink`, `orion_gpio_led_blink_set`; IRQ handlers `gpio_irq_set_type`, `gpio_irq_handler`, `orion_gpio_init`.

Dependencies: gpiolib, IRQ domain/generic-chip APIs, raw MMIO accessors, LED consumer API, debugfs, and local header `plat/orion-gpio.h`.

Integration role: exposes GPIO lines to gpiolib and maps per-pin interrupts onto a secondary IRQ space. `mpp.c` uses `orion_gpio_set_valid()` to mark which muxed pins may be used as GPIOs.

Risks: only two chips are supported via static `orion_gpio_chips[2]`. `orion_gpio_set_unused()` writes registers without locking during init, assuming safe early boot context. Both-edge IRQ emulation flips polarity in software and explicitly documents a race. `gpiochip_add_data()` return value is ignored, so failed registration would leave partial setup.

Study notes: the IRQ model is worth studying carefully: edge and level interrupts share the same top-level cause path but are split into two generic-chip types with different mask/ack registers.

## `sources/bpf-next/arch/arm/plat-orion/include/plat/addr-map.h`
Purpose: declarations for Orion CPU/MBUS address window programming.

Important symbols/configuration: `struct orion_addr_map_cfg` describes SoC window layout, remap capability, base MMIO, hardware IO coherency, and optional per-window callbacks; `struct orion_addr_map_info` describes one mapping tuple (`win/base/size/target/attr/remap`); init helpers `orion_config_wins`, `orion_setup_cpu_win`, `orion_setup_cpu_mbus_target`.

Dependencies: `struct mbus_dram_target_info` from MBUS code and MMIO access in the implementation not shown here.

Integration role: provides the contract used by platform PCIe/bridge/window setup code to program decode windows consistently across Orion variants.

Risks: fields are `const int`/`const u32` inside structs, so these objects are meant to be statically initialized and not mutated; callers must supply correct window geometry because there is no visible validation here.

Study notes: this header is the abstraction layer between generic Orion window logic and SoC-specific bridge register layouts.

## `sources/bpf-next/arch/arm/plat-orion/include/plat/common.h`
Purpose: prototypes for the common Orion device-registration helpers in `common.c`.

Important symbols/configuration: public `orion_*_init()` entry points for UARTs, RTC, GE, I2C, SPI, XOR, EHCI, SATA, crypto, and clockdev support.

Dependencies: forward declaration of `struct mv_sata_platform_data`, imported ethernet and EHCI platform headers, and `struct clk`.

Integration role: shared machine code includes this header to register peripherals without depending on `common.c` internals.

Risks: the include guard is broken as shown: it has `#ifndef __PLAT_COMMON_H` but never `#define __PLAT_COMMON_H`. Re-inclusion protection therefore does not work and could cause duplicate declarations or header-order fragility.

Study notes: the API surface mirrors the concrete singleton devices in `common.c`; it is an init-time BSP interface, not a runtime service layer.

## `sources/bpf-next/arch/arm/plat-orion/include/plat/irq.h`
Purpose: minimal public declaration for Orion primary IRQ controller initialization.

Important symbols/configuration: `orion_irq_init(unsigned int irq_start, void __iomem *maskaddr)`.

Dependencies: generic IRQ infrastructure in the implementation.

Integration role: machine init code passes the first Linux IRQ number and the mask register MMIO address to install the 32-line Orion interrupt chip.

Risks: very small API with no error return, so failures in the lower-level setup path are not surfaced to callers.

Study notes: pair this with `irq.c`; the header intentionally hides the generic-chip implementation details.

## `sources/bpf-next/arch/arm/plat-orion/include/plat/mpp.h`
Purpose: interface and encoding macros for Orion MPP (multi-purpose pin) configuration.

Important symbols/configuration: `MPP_NUM`, `MPP_SEL`, `GENERIC_MPP`, `MPP_INPUT_MASK`, `MPP_OUTPUT_MASK`, and `orion_mpp_conf()`.

Dependencies: callers are expected to construct encoded MPP entries, possibly with extra variant bits layered on top by SoC-specific headers.

Integration role: `orion_mpp_conf()` decodes these descriptors, programs mux registers, and synchronizes GPIO-validity state with `gpio.c`.

Risks: the encoding is bit-packed and manually extended by variants, so incorrect masks can silently program invalid mux settings. `GENERIC_MPP` only covers generic pin number/select/input/output semantics.

Study notes: understand this header before reading `mpp.c`; the encoded list format drives the whole MPP configuration loop.

## `sources/bpf-next/arch/arm/plat-orion/include/plat/orion-gpio.h`
Purpose: public Orion GPIO extensions beyond standard gpiolib.

Important symbols/configuration: `orion_gpio_set_unused`, `orion_gpio_set_blink`, `orion_gpio_led_blink_set`, `orion_gpio_set_valid`; capability flags `GPIO_INPUT_OK` and `GPIO_OUTPUT_OK`; init entry `orion_gpio_init()`.

Dependencies: gpiod descriptor API, IRQ domains, init/MMIO types.

Integration role: gives board/platform code a way to declare mux-valid GPIOs and invoke hardware blink support that generic gpiolib does not model directly.

Risks: `orion_gpio_init()` takes a fixed `int irq[4]` fan-in topology; callers must map GPIO groups correctly or interrupt routing will be wrong.

Study notes: `set_valid` is foundational: MPP code uses it to prevent clients from requesting pins configured for alternate functions.

## `sources/bpf-next/arch/arm/plat-orion/include/plat/pcie.h`
Purpose: public interface for Orion PCIe controller register access and config-space transactions.

Important symbols/configuration: helpers for device ID/revision/link state, bus-number get/set, reset/setup, and multiple config-read variants (`rd_conf`, `rd_conf_tlp`, `rd_conf_wa`) plus `wr_conf`.

Dependencies: `struct pci_bus`, MMIO base pointers, and PCI core code.

Integration role: machine-specific PCIe host code can use these low-level routines to manage the Orion PCIe block without duplicating register encodings.

Risks: low-level API directly exposes controller quirks (`_tlp`, `_wa` variants), so callers must pick the correct access method for their hardware errata path.

Study notes: the header suggests three read paths exist for normal operation, TLP/header-log fallback, and workaround memory windows; `pcie.c` shows the exact differences.

## `sources/bpf-next/arch/arm/plat-orion/include/plat/time.h`
Purpose: public declarations for Orion timer base registration and timer subsystem initialization.

Important symbols/configuration: `orion_time_set_base()` and `orion_time_init()`.

Dependencies: MMIO timer/bridge base addresses, timer1 clear-mask, IRQ number, and TCLK frequency.

Integration role: machine init code first supplies the timer register base, then initializes clocksource/clockevent integration for the platform.

Risks: split initialization means callers must set `timer_base` before using time functions; there is no visible guard against calling `orion_time_init()` first.

Study notes: the API separation exists because sched_clock/delay code and bridge interrupt setup use different address blocks.

## `sources/bpf-next/arch/arm/plat-orion/irq.c`
Purpose: installs the primary Orion interrupt controller as a generic 32-line level-triggered IRQ chip.

Important symbols/configuration: `orion_irq_init()` masks all interrupts, allocates a generic chip named `"orion_irq"`, and wires `irq_gc_mask_clr_bit` / `irq_gc_mask_set_bit` as mask/unmask operations.

Dependencies: generic IRQ chip APIs, MMIO `writel`, and platform header `plat/irq.h`.

Integration role: this is the root interrupt-controller setup that machine code invokes before secondary blocks such as GPIO chained IRQs.

Risks: no domain creation or DT translation shown here; it assumes a legacy IRQ-numbering model starting at `irq_start`. Allocation failures are not checked.

Study notes: intentionally minimal compared with `gpio.c`; the GPIO driver builds a secondary IRQ domain on top of this simpler primary controller.

## `sources/bpf-next/arch/arm/plat-orion/mpp.c`
Purpose: programs Orion MPP control registers and marks GPIO usability based on mux selections.

Important symbols/configuration: `mpp_ctrl_addr()` and `orion_mpp_conf()`. The latter reads current control registers, validates each encoded entry against `mpp_max` and `variant_mask`, updates 4-bit mux fields, and calls `orion_gpio_set_valid()` according to `MPP_INPUT_MASK` / `MPP_OUTPUT_MASK`.

Dependencies: MMIO access, kernel logging, `plat/mpp.h`, and GPIO validity hooks from `plat/orion-gpio.h`.

Integration role: bridges board pinmux setup with the GPIO driver’s software permission model.

Risks: register cache is fixed at `u32 mpp_ctrl[8]`, so very large `mpp_max` values are rejected. It uses `printk(KERN_DEBUG ...)` noisily during init. Invalid/unavailable MPP entries are skipped rather than failing hard.

Study notes: this is a good example of early ARM board code where mux programming and GPIO policy are tightly coupled.

## `sources/bpf-next/arch/arm/plat-orion/pcie.c`
Purpose: low-level Orion PCIe controller support covering link state, reset, decode-window programming, and config-space access.

Important symbols/configuration: register offsets/macros for BARs, decode windows, config address/data, mask/control/status, and soft reset. Key routines are `orion_pcie_reset`, `orion_pcie_setup_wins`, `orion_pcie_setup`, and config read/write helpers.

Dependencies: PCI core types/macros, MBUS DRAM topology via `mv_mbus_dram_info()`, `plat/addr-map.h`, and MMIO/delay helpers.

Integration role: programs the controller so PCIe BAR1 spans system DRAM, enables bus-master/memory/io decoding, enables interrupt lines A-D, and services config cycles for host bridge code.

Risks: `orion_pcie_setup_wins()` assumes DDR chip-select count fits available window slots and rounds aggregate DRAM size up to a power of two for BAR1, which may expose unused address space. Config accessors always return `PCIBIOS_SUCCESSFUL` except bad write size, so hardware access faults must be handled elsewhere.

Study notes: compare `rd_conf`, `rd_conf_tlp`, and `rd_conf_wa`; they encode different workarounds for devices behind the local bus or problematic config transactions.

## `sources/bpf-next/arch/arm/plat-orion/time.c`
Purpose: Orion timer driver implementing sched_clock, delay timer, free-running clocksource, and IRQ-driven clockevent.

Important symbols/configuration: bridge/timer register offsets; global state `bridge_base`, `bridge_timer1_clr_mask`, `timer_base`, `ticks_per_jiffy`; clockevent callbacks `orion_clkevt_next_event`, `shutdown`, `set_periodic`; `orion_time_init()`.

Dependencies: Linux clocksource/clockevents APIs, request_irq, sched_clock, MMIO timer helpers, and delay-timer registration.

Integration role: timer0 becomes a 32-bit down-counting free-running clocksource/sched_clock; timer1 becomes the periodic/oneshot event source driven through the bridge interrupt cause/mask registers.

Risks: global singleton state means only one Orion timer block is supported. `orion_time_init()` logs but otherwise tolerates `request_irq()` failure, leaving partial timer setup possible. The code assumes timer0 counts down and inverts reads with `~readl(...)`.

Study notes: the split between bridge interrupt registers and timer registers is the main hardware-specific nuance. Follow `orion_clkevt_next_event()` to see how one-shot mode arms timer1 and unmasks its bridge interrupt.

## `sources/bpf-next/arch/arm/probes/Makefile`
Purpose: Kbuild rules for ARM probe decoding support used by kprobes and uprobes.

Important symbols/configuration: always builds `decode.o`; `decode-arm.o` is used for uprobes and for kprobes when not building a Thumb-2 kernel; `decode-thumb.o` is added only under `CONFIG_THUMB2_KERNEL`; subdirectories `uprobes/` and `kprobes/` are config-gated.

Dependencies: `CONFIG_UPROBES`, `CONFIG_KPROBES`, `CONFIG_THUMB2_KERNEL`.

Integration role: selects the decode backends needed for the kernel’s instruction set and probe features.

Risks: ARM-vs-Thumb decoder inclusion is compile-time, so unsupported combinations rely on config correctness rather than runtime dispatch.

Study notes: this file is the quickest way to see that `decode-arm.c` and `decode-thumb.c` are shared decode libraries, not standalone probe handlers.

## `sources/bpf-next/arch/arm/probes/decode-arm.c`
Purpose: ARM-mode instruction decoder for probes, mapping 32-bit ARM opcodes to simulate/emulate/reject actions.

Important symbols/configuration: simulation helpers `simulate_bbl`, `simulate_blx1`, `simulate_blx2bx`, `simulate_mrs`, `simulate_mov_ipsp`; large decode tables such as `arm_1111_table`, `arm_cccc_000x_table`, and top-level `probes_decode_arm_table`; entry point `arm_probes_decode_insn()`.

Dependencies: `decode.h`/`decode-arm.h` macros and types (`DECODE_*`, `union decode_item`, `arch_probes_insn`, `decode_action`, checker arrays), plus `pt_regs` and ARM CPSR bits.

Integration role: classifies each ARM instruction into supported emulation, lightweight simulation, or outright rejection so kprobes/uprobes can safely single-step instrumented instructions without hardware single-step support.

Risks: correctness depends on the mask/match table ordering; the file explicitly warns not to reorder tests. Many instructions are intentionally rejected rather than emulated, especially mode/control/coproc cases. PC-relative and CPSR-affecting cases are delicate and encoded with custom checker constraints.

Study notes: read the comments on simulation vs emulation first. Then inspect `probes_decode_arm_table[]`: it is effectively a hand-built decode tree from broad opcode classes down to specific instruction forms.

## `sources/bpf-next/arch/arm/probes/decode-arm.h`
Purpose: ARM decoder interface and action enumeration shared with probe backends.

Important symbols/configuration: `enum probes_arm_action` names all ARM decode outcomes (`PROBES_BRANCH_IMM`, `PROBES_LOAD`, `PROBES_BITFIELD`, `PROBES_LDMSTM`, etc.); prototypes for the simulation helpers; declaration of `probes_decode_arm_table` and `arm_probes_decode_insn()`.

Dependencies: `decode.h` for core probe-decode types.

Integration role: defines the action namespace consumed by decode tables here and by execution/emulation logic elsewhere in the probes subsystem.

Risks: action enums are ABI-like within the probe subsystem; table entries and action handler arrays must stay in sync.

Study notes: this header is best read alongside `decode-arm.c`; the enum gives a compact inventory of which ARM instruction families are supported.

## `sources/bpf-next/arch/arm/probes/decode-thumb.c`
Purpose: Thumb/Thumb-2 instruction decoder for probes, covering both 16-bit and 32-bit encodings plus IT-block-aware single-step behavior.

Important symbols/configuration: many decode subtrees for T32/T16 opcode classes (`t32_table_*`, `t16_table_1011`), exported top-level tables `probes_decode_thumb32_table` and `probes_decode_thumb16_table`, IT-aware helpers `thumb_check_cc`, `thumb16_singlestep`, `thumb32_singlestep`, and decode entry points `thumb16_probes_decode_insn()` / `thumb32_probes_decode_insn()`.

Dependencies: `decode.h`, `decode-thumb.h`, module/kernel headers, and CPSR IT-state helpers/macros.

Integration role: enables safe probing of Thumb instructions by decoding them into simulation/emulation actions and by advancing IT state after single-stepping, which is specific to Thumb conditional execution.

Risks: Thumb decode space is dense and irregular; many instruction classes are rejected to avoid unsafe semantics. IT-block handling is subtle, and correctness depends on updating `regs->ARM_cpsr = it_advance(...)` after emulation.

Study notes: the file separates T32 and T16 clearly. Start from the two public tables, then examine `thumb*_probes_decode_insn()` to see how condition checking differs from ARM mode.

## `sources/bpf-next/arch/arm/probes/decode-thumb.h`
Purpose: interface and action enums for Thumb/T32 probe decoding.

Important symbols/configuration: IT-state macros `in_it_block(cpsr)` and `current_cond(cpsr)`; `enum probes_t32_action` and `enum probes_t16_action`; public decode table declarations and decode function prototypes.

Dependencies: `decode.h` for shared decoder types and helper declarations.

Integration role: standardizes the action IDs used by Thumb decode tables and by their execution handlers elsewhere in the probes code.

Risks: IT-state macros encode CPSR bitfield assumptions directly; any architectural mismatch would affect conditional execution handling across all Thumb probes.

Study notes: the header usefully documents the CPSR layout assumptions for IT blocks, which explains why Thumb single-step code cannot reuse the ARM condition-check path directly.
