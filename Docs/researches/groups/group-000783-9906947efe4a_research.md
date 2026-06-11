## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_mc.h`
- Purpose: BCM1480 memory-controller bitfield catalog for channel-local and global registers: chip-select layout, row/column/bank mapping, DRAM commands/modes, DLL/drive tuning, ECC, and timing.
- Important symbols: `V_BCM1480_MC_CONFIG_DEFAULT`, DRAM command enums/macros (`K_/V_BCM1480_MC_COMMAND_*`), `V_BCM1480_MC_DRAMMODE_DEFAULT`, `V_BCM1480_MC_TIMING_DEFAULT`, DLL/ODT groups, and global ECC/interleave fields near the end.
- Dependencies: built entirely on `sb1250_defs.h` helpers (`_SB_MAKEMASK`, `_SB_MAKEVALUE`, `_SB_GETVALUE`) plus heavy `SIBYTE_HDR_FEATURE(1480, PASS2)` gating for DDR2/ODT/new timing fields.
- Integration role: paired with `bcm1480_regs.h` register offsets; board/early-memory code can compose 64-bit CSR values without hardcoding shifts or masks.
- Risks/study notes: this header mixes multiple register namespaces under repeated names like `S_BCM1480_MC_INTLV0`; several fields only exist on PASS2; and there is at least one naming inconsistency (`M_DATA_ECC_INVERT` uses the ECC shift symbol), so consumers need to cross-check register context carefully.

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_regs.h`
- Purpose: absolute physical addresses and relative offsets for BCM1480-only or BCM1480-changed blocks: memory controller, L2, PCI-X, extra MAC/DUART resources, IMR, PM, HSP, node controller, HR, and the BCM1480 physical map.
- Important symbols: `A_BCM1480_MC_BASE()/A_BCM1480_MC_REGISTER()`, BCM1480 IMR/alias mailbox builders, `A_BCM1480_PM*`, `A_BCM1480_HSP_*`, `A_BCM1480_NC_*`, and the `A_BCM1480_PHYS_*` address-map constants.
- Dependencies: layers on `sb1250_regs.h` and `sb1250_defs.h`; this is explicitly a delta header, reusing SB1250 names where blocks are compatible.
- Integration role: central address source for low-level MIPS code that maps/performs CSR reads and writes against BCM1480 peripherals.
- Risks/study notes: there are visible maintenance hazards, notably `BCM1480_IMR_ALIAS_MAILBOX_SPACING` is written as octal `0100` even though nearby addresses imply `0x100`, and `A_BCM1480_SWTRC_MATCH_TAG_MAKS_0` is misspelled while later macros reference `...MASK_0`; both deserve scrutiny before use.

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_scd.h`
- Purpose: BCM1480-specific System Control/Debug definitions: system configuration, watchdog reset routing, extended performance counters, address-trap agent encoding, and trace-control deltas.
- Important symbols: part IDs (`K_SYS_PART_*`), `M_/S_/V_/G_BCM1480_SYS_*` for `SCD_SYSTEM_CFG`, watchdog reset types (`K_BCM1480_SCD_WDOG_RESET_*`), `M_BCM1480_SPC_CFG_CLEAR/ENABLE`, address-trap agent IDs, and trace-mode fields.
- Dependencies: includes `sb1250_scd.h` and keeps the “what changed from 1250” model; uses `sb1250_defs.h` feature/bitfield helpers.
- Integration role: lets runtime probe chip type/pass and then program BCM1480-specific SCD behavior while still sharing common SB1250 code paths where possible.
- Risks/study notes: many BCM1480 symbols intentionally shadow SB1250 concepts with different layouts, so using generic `A_SCD_*`/`M_SPC_*` names on the wrong chip is dangerous; `M_BCM1480_SYS_RESERVED32` spans an unusually large mask and is worth double-checking against the manual.

## `sources/bpf-next/arch/mips/include/asm/sibyte/bigsur.h`
- Purpose: board descriptor for the BigSur BCM91x80A/B platform, defining board name, feature flags, and generic-bus chip-select/GPIO/interrupt assignments for LEDs, IDE, and PCMCIA.
- Important symbols: `SIBYTE_BOARD_NAME`, `SIBYTE_HAVE_PCMCIA`, `SIBYTE_HAVE_IDE`, `LEDS_CS/LEDS_PHYS`, `IDE_CS/IDE_PHYS`, `PCMCIA_CS/PCMCIA_PHYS`, and derived interrupt numbers like `K_INT_GB_IDE`.
- Dependencies: includes `sb1250.h` and `bcm1480_int.h`; activation is Kconfig-driven via `CONFIG_SIBYTE_BIGSUR`.
- Integration role: supplies board-local constants consumed by generic board bring-up and low-level drivers via `board.h`.
- Risks/study notes: every resource definition is compile-time conditional, so generic code must tolerate features disappearing when the matching `SIBYTE_HAVE_*` macro is absent.

## `sources/bpf-next/arch/mips/include/asm/sibyte/board.h`
- Purpose: board-selection shim that includes the right board header and exposes a common `setleds` interface for C and assembly.
- Important symbols: conditional includes for `swarm.h`, `sentosa.h`, `bigsur.h`; `swarm_setup(void)`; assembly macro `setleds(...)`; C `setleds(char *str)` declaration or no-op fallback.
- Dependencies: entirely Kconfig-driven through `CONFIG_SIBYTE_*` symbols and board-specific headers that define `LEDS_PHYS`.
- Integration role: a single include point for platform code that wants board capabilities without knowing the concrete board header.
- Risks/study notes: the `setleds` API exists only when `LEDS_PHYS` is defined; otherwise it silently compiles to nothing, so callers cannot assume LED output is always present.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250.h`
- Purpose: top-level SiByte public header exposing release/version constants, IRQ counts, runtime SoC/pass globals, IRQ mask/unmask entry points, time-init hook, and common utility macros.
- Important symbols: `SIBYTE_RELEASE`, `SB1250_NR_IRQS`, `BCM1480_NR_IRQS`, externs `sb1_pass/soc_pass/soc_type/periph_rev/zbbus_mhz`, IRQ APIs for SB1250 and BCM1480, `AT_spin`, and `IOADDR(a)`.
- Dependencies: includes `addrspace.h`, `sb1250_scd.h`, and `bcm1480_scd.h` for revision probing; non-assembler users get function prototypes and runtime globals.
- Integration role: shared umbrella include for SiByte platform code that needs both compile-time constants and runtime SoC identification.
- Risks/study notes: this file intentionally mixes SB1250 and BCM1480 entry points, so callers must already know which controller/IRQ topology they are targeting.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_defs.h`
- Purpose: foundational bitfield, feature-gating, and CSR-access macro layer used by nearly every other SiByte header.
- Important symbols: `SIBYTE_HDR_FMASK_*`, `SIBYTE_HDR_FEATURE*` predicates, naming-convention comments, `_SB_MAKE64/_SB_MAKEMASK/_SB_MAKEVALUE/_SB_GETVALUE`, and `SBWRITECSR/SBREADCSR`.
- Dependencies: assumes ANSI C89 preprocessing and 64-bit integer support; CSR access additionally assumes `__mips64` and `PHYS_TO_K1`.
- Integration role: normalizes chip/pass conditional compilation and register field construction across SB1250/112x/1480 families.
- Risks/study notes: `_SB_MAKEMASK(v, n)` computes `(1 << v) - 1`, which is undefined for `v == 64`; several downstream headers request 64-bit-wide masks, so this macro family is a systemic sharp edge.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_dma.h`
- Purpose: register fields and descriptor layouts for Ethernet/serial DMA engines plus the generic data mover.
- Important symbols: DMA config fields (`M_DMA_*`, `S_DMA_*`), descriptor formats `DSCRA/DSCRB`, Ethernet RX/TX status bits, serial status bits, data-mover descriptor base/current-address fields, and pass-gated CRC/checksum extensions.
- Dependencies: built on `sb1250_defs.h`; many definitions are enabled only for `1250 PASS3`, `112x PASS1`, or any `1480`.
- Integration role: consumed with `sb1250_regs.h`/MAC/SER register maps to build rings, interpret descriptors, and program checksum/CRC offload.
- Risks/study notes: descriptor semantics vary materially by chip/pass, especially unaligned-ring support and option bits; callers must also heed comments that some address fields are masked raw addresses, not pre-shifted values.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_genbus.h`
- Purpose: generic-bus, PCMCIA, GPIO, and drive-strength field definitions for external bus timing and board I/O wiring.
- Important symbols: `M_/S_/V_/G_IO_*` timing/config fields, PCMCIA config/status bits, GPIO interrupt type encodings, and BCM1480-only PCMCIA mode / GPIO additional-type definitions.
- Dependencies: uses `sb1250_defs.h` feature gates so later-pass or BCM1480-only bus features appear conditionally.
- Integration role: paired with generic-bus register addresses from `sb1250_regs.h`/`bcm1480_regs.h` and board headers like `bigsur.h`.
- Risks/study notes: several fields change availability across passes, so a board driver that hardcodes burst, PCMCIA-mode, or extra GPIO interrupt behavior is not portable across the SiByte family.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_int.h`
- Purpose: SB1250/112x interrupt-source numbering, masks, and interrupt-mapper/LDT interrupt-format helpers.
- Important symbols: `K_INT_*` source IDs, `M_INT_*` masks, processor pin targets `K_INT_MAP_*`, and LDT interrupt message/vector fields.
- Dependencies: only `sb1250_defs.h`; some sources are pass-gated, and this header models the 64-source SB1250-style mapper rather than the BCM1480 128-source layout.
- Integration role: used by low-level interrupt setup, board IRQ wiring, and any code that maps hardware event numbers into IMR state.
- Risks/study notes: interrupt numbers are compile-time ABI for platform code; conditional inclusion of sources like cycle counters or MAC channel 1 means assumptions about fixed IDs can silently break across chip revisions.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_l2c.h`
- Purpose: SB1250/112x L2 cache tag/register field definitions and management-address encoding.
- Important symbols: `M_/S_/V_/G_L2C_TAG_*`, `M_/S_/V_/G_L2C_MGMT_*`, `A_L2C_MGMT_TAG_BASE`, geometry constants `L2C_ENTRIES_PER_WAY` and `L2C_NUM_WAYS`, plus later-pass `L2C_MISC_*` bits.
- Dependencies: based on `sb1250_defs.h`; later-pass misc-control definitions are conditionally compiled.
- Integration role: lets cache-management/debug code construct management addresses and decode raw tag/ECC state.
- Risks/study notes: geometry is fixed here to the SB1250 4-way layout; BCM1480 has different L2 constants in its own headers, so mixing them would corrupt cache-management math.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_ldt.h`
- Purpose: HyperTransport/LDT type-1 configuration-space offsets and bitfields for the SB1250/112x bridge interface.
- Important symbols: register offsets `R_LDT_TYPE1_*`, 32-bit field helpers for device ID/class/header/status/bridge/link/SRI/error registers, and canonical vendor/device IDs.
- Dependencies: uses `sb1250_defs.h` and the `_32` bitfield helpers because config-space registers are treated as 32-bit values.
- Integration role: platform HT/LDT init code can program bridge/link behavior and decode link/error state without hardcoded masks.
- Risks/study notes: many comments explicitly assume a combined 32-bit read of command+status style registers; reading the wrong width or wrong offset would invalidate these masks.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_mac.h`
- Purpose: Ethernet MAC register-field catalog for configuration, enable/status/interrupts, RMON-adjacent control, address filters, MDIO, and DMA-channel packing.
- Important symbols: `M_MAC_*` config bits, speed/bypass/flow-control enums, packed channel status helpers (`M_MAC_STATUS_*`), frame/VLAN/filter fields, and MDIO pin-control bits.
- Dependencies: relies on `sb1250_defs.h`; many features are pass-gated, with BCM1480 enabling extras like timestamping and split-channel related fields.
- Integration role: used with `sb1250_regs.h` MAC register offsets and `sb1250_dma.h` descriptor semantics to configure SiByte Ethernet ports.
- Risks/study notes: one 64-bit status register packs RX0/RX1/TX0/TX1 substatus at fixed shifts, so interrupt code must shift/mask per channel correctly; several fields change definition across chip passes.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_mc.h`
- Purpose: SB1250/112x memory-controller bitfields covering channel config, clocking, DRAM command/mode, timing, chip-select address windows, interleave mapping, and ECC-test controls.
- Important symbols: `V_MC_CONFIG_DEFAULT`, `V_MC_CLKCONFIG_DEFAULT`, DRAM commands `V_MC_COMMAND_*`, timing defaults `V_MC_TIMING_DEFAULT`, chip-select start/end/interleave/row/col/bank selectors, and page-policy attributes.
- Dependencies: uses `sb1250_defs.h` plus pass-gated fields for later SB1250/112x revisions.
- Integration role: complements `sb1250_regs.h` memory-controller offsets so boot code can synthesize CSR values for DRAM bring-up.
- Risks/study notes: default values encode errata-sensitive behavior; field meanings are tightly tied to raw hardware address bit positions, so these macros are useful only when paired with the correct memory topology.

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_regs.h`
- Purpose: canonical SB1250/112x absolute addresses and relative offsets for memory controller, L2, PCI/LDT, MAC/DMA, DUART, serial, generic bus, GPIO, SMBus, timers, IMR, trace, generic DMA, and the physical map.
- Important symbols: `A_*_BASE`, `R_*` offset families, address-builder macros like `A_MAC_REGISTER`, `A_MAC_DMA_REGISTER`, `A_DUART_CHANREG`, `A_IMR_REGISTER`, `A_MAILBOX_REGISTER`, and `A_SCD_PERF_CNT(n)`.
- Dependencies: only `sb1250_defs.h`; many entire blocks are wrapped in `SIBYTE_HDR_FEATURE_1250_112x` or later-pass guards.
- Integration role: this is the address backbone for nearly all other SiByte headers and low-level drivers.
- Risks/study notes: the file mixes absolute addresses with relative offsets by design, so misuse of `A_*` versus `R_*` is easy; it also contains an explicit warning that `MAC_NUM_PORTS` is not universally correct and depends on SoC type.
