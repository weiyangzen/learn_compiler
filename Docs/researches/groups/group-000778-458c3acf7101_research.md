## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ipd.h`
- Purpose: thin inline control layer for the OCTEON IPD (Input Packet Data) block. It exposes setup, enable/disable, and shutdown-time pointer draining for packet/WQE buffering.
- Important symbols: `enum cvmx_ipd_mode` selects where packet blocks are cached (`STT`, `STF`, hybrid first-block modes). `CVMX_ENABLE_LEN_M8_FIX` gates a model-specific length fix. `cvmx_ipd_config()`, `cvmx_ipd_enable()`, `cvmx_ipd_disable()`, and `cvmx_ipd_free_ptr()` are the operational entry points.
- Dependencies: includes `octeon-feature.h`, `cvmx-ipd-defs.h`, and `cvmx-pip-defs.h`; relies on CSR access helpers (`cvmx_read_csr`, `cvmx_write_csr`), model/feature probes (`OCTEON_IS_MODEL`, `octeon_has_feature`), FPA pool helpers, and pointer conversion helpers defined elsewhere.
- Integration role: bridges generated/low-level CSR definitions to runtime setup code. `cvmx_ipd_config()` programs skip sizes, mbuf size, back pointers, WQE pool, and control flags; `cvmx_ipd_free_ptr()` is cleanup logic for reclaiming prefetched packet/WQE buffers before pool shutdown.
- Risks: almost no argument validation despite comments requiring relationships like `first_back == first_mbuff_skip / 128`; direct CSR mutation can race if multiple users touch IPD concurrently; cleanup path is heavily model-specific and easy to misapply; hard-coded pool choice changes when `no_wptr` is set.
- Study notes: `cvmx_ipd_free_ptr()` is the most behavior-rich part. It walks multiple IPD FIFOs, frees physical pointers back to FPA pools, then resets both IPD and PIP, so it is effectively a hardware drain-and-reset sequence.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2c-defs.h`
- Purpose: register-address and bitfield definition header for the L2 cache controller CSR block.
- Important symbols: `CVMX_L2C_*` macros map fixed CSR addresses and indexed per-block/per-counter address formulas. Unions like `cvmx_l2c_cfg`, `cvmx_l2c_ctl`, `cvmx_l2c_dbg`, `cvmx_l2c_pfctl`, `cvmx_l2c_tadx_tag`, and ECC/error unions describe register layouts.
- Dependencies: includes `uapi/asm/bitfield.h` for `__BITFIELD_FIELD`; assumes `CVMX_ADD_IO_SEG` is available from surrounding OCTEON headers.
- Integration role: foundational ABI/header layer for any L2 control code. Higher-level code can compose typed CSR values instead of manual shifts and masks.
- Risks: raw addresses and field widths are hardware-ABI sensitive; misuse of block/count indices is only partly guarded by masking in macros; no endianness-specialized structs here, so correctness depends on the `__BITFIELD_FIELD` abstraction.
- Study notes: the file cleanly separates controller-global CSRs (`CFG`, `CTL`, `DBG`, `PFCTL`) from per-TAD/per-tag arrays, which hints at how later code should distinguish global cache policy from per-bank diagnostics.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2c.h`
- Purpose: public interface declaration for L2 cache control, performance counting, locking, flushing, and geometry queries.
- Important symbols: cache geometry macros (`CVMX_L2C_IDX_ADDR_SHIFT`, `CVMX_L2C_IDX_MASK`, aliasing helpers), `union cvmx_l2c_tag`, `enum cvmx_l2c_event`, `enum cvmx_l2c_tad_event`, and function declarations such as `cvmx_l2c_config_perf`, `cvmx_l2c_lock_line`, `cvmx_l2c_flush`, and `cvmx_l2c_get_num_assoc`.
- Dependencies: includes `uapi/asm/bitfield.h`; concrete implementations are not present here. The deprecated wrapper `cvmx_get_l2c_tag()` preserves older call sites.
- Integration role: API layer above the raw `*-defs.h` register maps. Other code can depend on stable L2C operations without knowing register encodings.
- Risks: many operations are documented as single-core-only because they use debug features; callers must honor that manually. Deprecated macros and wrappers keep compatibility but can preserve outdated usage patterns. Geometry macros depend on runtime functions, so they are not constant expressions.
- Study notes: comments are valuable here because implementations are absent. In particular, partition-mask semantics are inverted from many APIs: `0` means a way may be evicted, `1` means blocked/reserved.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2d-defs.h`
- Purpose: compact register definition header for L2 data-array error and fuse-related CSRs.
- Important symbols: `CVMX_L2D_ERR`, `CVMX_L2D_FUS3`, plus unions `cvmx_l2d_err` and `cvmx_l2d_fus3`.
- Dependencies: uses `CVMX_ADD_IO_SEG`; unlike some neighboring headers it does not include `bitfield.h`, so it assumes bitfield support macros are already visible through prior includes.
- Integration role: supplements L2 controller code with data-array ECC/repair control details, likely for diagnostics, interrupt enablement, and bring-up tuning.
- Risks: very sparse header, so inclusion-order sensitivity is higher; the missing explicit `bitfield.h` include can break standalone use. Field names like `bmhclsel` and `ema_ctl` are hardware-specific and opaque without external docs.
- Study notes: this file is best read as a narrow adjunct to L2 error handling rather than a standalone interface; it only exposes enable/error state and fuse tuning, not operational helpers.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2t-defs.h`
- Purpose: L2 tag-array error register definition header, with model-specific register layout variants.
- Important symbols: `CVMX_L2T_ERR` and `union cvmx_l2t_err`, which contains generic `s` plus per-model overlays (`cn30xx`, `cn31xx`, `cn38xx`, `cn50xx`, `cn52xx`).
- Dependencies: includes `uapi/asm/bitfield.h`; requires `CVMX_ADD_IO_SEG`.
- Integration role: gives low-level software a typed way to decode tag ECC errors, lock errors, failing set/address, and interrupt-enable bits across several OCTEON families.
- Risks: model overlay selection is entirely on the caller; using the wrong struct variant would silently misdecode fields. This is an ABI-sensitive union where family detection must happen outside the file.
- Study notes: the multiple overlays show that even “same register name” is not stable across chip families, which is a recurring pattern in these OCTEON headers.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-led-defs.h`
- Purpose: CSR map for the LED controller, including blink/cylon timing, polarity, port formatting, and user-defined display data.
- Important symbols: address macros like `CVMX_LED_EN`, `CVMX_LED_PRT_STATUSX`, `CVMX_LED_UDD_DAT_SETX`; unions such as `cvmx_led_blink`, `cvmx_led_prt_fmt`, `cvmx_led_udd_datx`.
- Dependencies: depends on `CVMX_ADD_IO_SEG` and uses explicit `#ifdef __BIG_ENDIAN_BITFIELD` layouts instead of `__BITFIELD_FIELD`.
- Integration role: likely consumed by board/platform code that drives front-panel or diagnostic LEDs through simple CSR writes.
- Risks: endianness handling is manual in every union, so consistency matters; the header provides no semantic helpers, only raw layouts. Indexed macros mask offsets but do not validate intended LED/port range beyond simple bit masking.
- Study notes: compared with the cache and memory headers, this one is straightforward: mostly single-register controls with small fields and little family branching.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-lmcx-defs.h`
- Purpose: very large register-definition header for the LMC/DDR memory controller, covering initialization, timing, ECC, leveling, PLL/DLL tuning, on-die termination, scrambling, characterization, and per-family variations.
- Important symbols: hundreds of `CVMX_LMCX_*` CSR macros plus family-dispatching inline address helpers (`CVMX_LMCX_DUAL_MEMCFG`, `CVMX_LMCX_ECC_SYND`, `CVMX_LMCX_FADR`, `CVMX_LMCX_NXM`). Union families include core config/control (`cvmx_lmcx_config`, `control`, `ctl`, `ctl1`), timing (`timing_params0/1`, `slot_ctl*`), training (`read_level_*`, `rlevel_*`, `wlevel_*`), PLL/DLL (`pll_*`, `dll_*`), and ECC/error (`ecc_synd`, `int`, `fadr`).
- Dependencies: relies on `CVMX_ADD_IO_SEG`, OCTEON family identification (`cvmx_get_octeon_family`, `OCTEON_*`, `OCTEON_FAMILY_MASK`), and manual `__BIG_ENDIAN_BITFIELD` structs.
- Integration role: this is the hardware ABI surface for DRAM bring-up and runtime memory-controller management. Any serious OCTEON DDR init/training code will depend on these exact encodings.
- Risks: highest complexity in the group. Family-specific struct overlays and address formulas make misuse easy; many fields are timing-critical and undocumented here; some names encode DDR2/DDR3-era behavior directly, so portability is poor. The file is also hard to audit because functional groupings are interleaved with per-model overlays.
- Study notes: read it by subsystem, not linearly: 1. address-selection helpers, 2. base config/control, 3. PLL/DLL, 4. leveling/training, 5. ECC/error, 6. ODT/scramble/characterization. The family overlays are the key theme.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-mio-defs.h`
- Purpose: master CSR definition header for multiple MIO blocks: boot bus/DMA, MMC/SD (`EMM`), efuses, GPIO compensation, NAND DMA, PLL settings, PTP clocking, QLM config, reset control, TWSI/I2C, and UARTs.
- Important symbols: large CSR macro families (`CVMX_MIO_BOOT_*`, `CVMX_MIO_EMM_*`, `CVMX_MIO_FUS_*`, `CVMX_MIO_PTP_*`, `CVMX_MIO_RST_*`, `CVMX_MIO_TWSX_*`, `CVMX_MIO_UARTX_*`, `CVMX_MIO_UART2_*`) and corresponding unions for each register. Many unions have chip-family overlays, especially efuse and reset/boot registers.
- Dependencies: uses `CVMX_ADD_IO_SEG` and manual `__BIG_ENDIAN_BITFIELD` layout blocks throughout; depends on external family selection logic when choosing union variants.
- Integration role: central low-level SoC header for miscellaneous IO and platform-management blocks. It defines much of the non-networking hardware control ABI that board support and drivers would need.
- Risks: breadth is the main risk. One header spans many unrelated subsystems, so mistakes in inclusion or interpretation can have large blast radius. Family-specific fuse/reset fields are especially easy to misread, and many registers expose security/boot-strap state where wrong writes could be destructive in real hardware.
- Study notes: the header is best treated as a register encyclopedia. For focused study, isolate by prefix: `BOOT`, `EMM`, `FUS`, `PTP`, `RST`, `TWS`, `UART`. The efuse sections are the densest and most model-divergent.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-mixx-defs.h`
- Purpose: CSR definitions for the MIX block, apparently a ring-based IO/MAC interface with inbound/outbound rings, counters, watermarks, timestamping, and interrupts.
- Important symbols: `CVMX_MIXX_*` address macros and unions like `cvmx_mixx_ctl`, `iring1/2`, `oring1/2`, `ircnt`, `orcnt`, `isr`, `intena`, `tsctl`, `tstamp`.
- Dependencies: uses `CVMX_ADD_IO_SEG` and manual endian-conditioned structs; some unions include `cn52xx` overlays.
- Integration role: provides the low-level descriptor-ring register ABI for a device block that moves data through input/output rings and optionally timestamps traffic/events.
- Risks: semantics are only partially obvious from names, so caller code must know the producer/consumer model. Ring base/size and doorbell/tail-pointer fields are easy sources of off-by-one or alignment bugs. Like the other block headers, variant overlays must match the actual chip family.
- Study notes: the file has a coherent structure: ring base/size registers, ring counters/watermarks, interrupt/status registers, then timestamp control/data. That makes it easier to map to a driver’s init/start/IRQ flow than many of the larger headers.
