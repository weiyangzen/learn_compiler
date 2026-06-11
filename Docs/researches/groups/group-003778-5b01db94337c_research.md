## `sources/bpf-next/include/linux/mfd/mt6357/registers.h`
Purpose: exhaustive register address map for the MediaTek MT6357 PMIC. This file is pure data: no structs, helpers, or bitfield masks, just symbolic offsets.

Important symbols/configuration: names are grouped by hardware block and page-like address ranges. Common patterns are `*_SET`/`*_CLR` shadow write registers, `*_DSN_ID`/`*_REV0` identification registers, and `*_ELR*`/`*_DBG*` diagnostics. Major functional regions visible here include GPIO, RTC, charger, battery monitor/FGADC, AUXADC, buck regulators, LDO regulators, audio, and accessory detection.

Dependencies/integration role: downstream MFD, regulator, RTC, charger, ADC, and audio drivers depend on these offsets as their register ABI. This header is the single source of truth for raw MT6357 register locations.

Risks: the file is large and manually maintained, so off-by-one-page or wrong-family reuse is an obvious hazard. Because there are no masks or access semantics here, callers must know field layouts elsewhere. Similar names across adjacent blocks (`TOP_*`, `SCK_TOP_*`, `PSC_TOP_*`, `LDO_*`) make variant mixups easy.

Study notes: the layout is visibly block-oriented. RTC starts around `0x580`, AUXADC around `0x1000`, buck regulators around `0x1400`, LDOs around `0x1880`, and audio around `0x2080`. Treat it as a hardware memory map, not as a behavioral description.

## `sources/bpf-next/include/linux/mfd/mt6358/core.h`
Purpose: shared IRQ topology definitions for the MT6358 PMIC family.

Important symbols/configuration: `struct irq_top_t` describes one interrupt top block: hardware IRQ base, number of interrupt registers, enable/status register bases and per-register stride shifts, plus the bit position in the top-level status register. `struct pmic_irq_data` packages the whole PMIC IRQ layout, with software enable/cache arrays and a pointer to the per-top descriptors. `enum mt6358_irq_top_status_shift` names the top-level interrupt groups. `enum mt6358_irq_numbers` assigns flattened hardware IRQ numbers, with explicit gaps for register-bank boundaries. The `MT6358_IRQ_*_BASE` and `MT6358_IRQ_*_BITS` macros derive group spans, and `MT6358_TOP_GEN(sp)` auto-builds an `irq_top_t` initializer from register/macro naming conventions.

Dependencies: this header assumes register names from `mt6358/registers.h` and `MTK_PMIC_REG_WIDTH` from shared PMIC code. It also uses `bool`.

Integration role: it is the metadata layer that lets a common IRQ driver translate top-level PMIC status registers into nested Linux IRQs.

Risks: the design is macro-coupled to exact symbol naming. Explicit numbering gaps mean callers must not assume dense IRQ IDs. The hardcoded `en_reg_shift = 0x6` and `sta_reg_shift = 0x2` encode register spacing assumptions.

Study notes: the IRQ namespace is partitioned by hardware block, not by driver subsystem. Reading the `*_BASE` and `*_BITS` macros is the fastest way to see how the interrupt banks are packed.

## `sources/bpf-next/include/linux/mfd/mt6358/registers.h`
Purpose: partial MT6358 register map focused on blocks that common MFD, RTC, IRQ, and regulator code need, rather than a full-chip dump.

Important symbols/configuration: top interrupt registers, RTC register window, per-buck `CON/DBG/ELR` offsets, per-LDO control/monitor offsets, and analog control registers. There are several alias macros that normalize special cases, such as `MT6358_BUCK_VCORE_SSHUB_*`, `MT6358_LDO_VCN33_BT_CON1`, and `MT6358_LDO_VCN33_WIFI_CON1`. The comment near the end documents MT6366 compatibility aliases that intentionally keep MT6358-style names.

Dependencies: consumed by IRQ, RTC, and regulator drivers. It pairs directly with `mt6358/core.h` for interrupt register names.

Integration role: this is the stable symbolic register namespace for MT6358-family driver code, including some cross-chip compatibility mapping.

Risks: it is not a full register map, so absence of a symbol does not mean the block does not exist. Several aliases map one symbolic name onto another register, which hides layout differences and can obscure which hardware block is really being touched.

Study notes: compared with `mt6357/registers.h`, this file is much more curated. Compared with `mt6359/registers.h`, it has fewer explicit per-field mask/shift definitions and mostly stops at register addresses.

## `sources/bpf-next/include/linux/mfd/mt6359/core.h`
Purpose: IRQ topology definitions for MT6359-family PMICs, analogous to MT6358 but with a different interrupt numbering layout.

Important symbols/configuration: `enum mt6359_irq_top_status_shift` names the top-level interrupt blocks; notably `MT6359_AUD_TOP = 7`, leaving a gap in the numbering. `enum mt6359_irq_numbers` defines the flattened PMIC hardware IRQ space, again with explicit numeric jumps. The `MT6359_IRQ_*_BASE` and `MT6359_IRQ_*_BITS` macros compute per-top ranges. `MT6359_TOP_GEN(sp)` builds per-top IRQ descriptors using a shared naming convention and `MTK_PMIC_REG_WIDTH`.

Dependencies: register names come from `mt6359/registers.h`; the macro also assumes the `struct irq_top_t` shape defined elsewhere in the PMIC MFD stack.

Integration role: provides the chip-specific IRQ geometry needed by the common MediaTek PMIC IRQ framework.

Risks: IRQ numbering is sparse and begins effectively at `1` for buck IRQs, so code must not assume zero-based dense hardware numbering. The macro contract is brittle: a renamed register symbol or changed stride breaks generation.

Study notes: the top-level shape matches MT6358 conceptually, but the actual IRQ population differs, especially in buck/LDO rails and the exact sparse numbering points.

## `sources/bpf-next/include/linux/mfd/mt6359/registers.h`
Purpose: MT6359 register definitions for IRQ/RTC/regulator support, plus a large set of field address/mask/shift macros for regulator control and readback.

Important symbols/configuration: the first part exposes key register offsets for top IRQ blocks, RTC, bucks, LDOs, analog control, and audio interrupt status. The second half is the most semantically rich part: `RG_*` macros describe programmable control fields, `DA_*` macros describe monitored/readback fields, and companion `*_MASK` / `*_SHIFT` macros define field widths. Examples include enable state, low-power bits, voltage selection fields, SSHUB-specific rails, multi-source enable switches, and force-PWM/FCCM mode controls.

Dependencies: intended for regulator and PMIC control code; also shared with RTC and IRQ users. It relies on other code to do regmap read/modify/write using these addresses and masks.

Integration role: this header is close to a hardware programming ABI for MT6359 regulators. It does more than name registers; it encodes where important fields live.

Risks: it is easy to pair the wrong mask/shift with the wrong address because the file is long and repetitive. Field widths vary by rail (`0x7F`, `0x3F`, `0xF`), so generic code must not assume one encoding. Some subsystems present here, such as VPU-related registers, are not reflected in the visible IRQ enum, so consumers need chip-specific knowledge rather than assuming one-to-one coverage.

Study notes: the presence of both `RG_` and `DA_` macros suggests a split between software-programmed setpoints and hardware-observed state. That distinction is important when reading back regulator status versus configuring it.

## `sources/bpf-next/include/linux/mfd/mt6359p/registers.h`
Purpose: MT6359P variant-specific register and field definitions. This is not a generic MT6359 header; it captures address deltas and extra controls for the `P` variant.

Important symbols/configuration: `MT6359P_CHIP_VER` identifies the variant. The file defines selected raw register offsets, then a large alias layer similar to MT6359’s regulator field mapping. `MT6359P_TOP_TRAP`, `MT6359P_TOP_TMA_KEY`, `MT6359P_VM_MODE_ADDR`, `MT6359P_TMA_KEY_ADDR`, and `TMA_KEY` indicate an unlock or privileged-write mechanism. Several regulator ELR/monitor addresses differ from MT6359, and there is explicit support for a GPU11 SSHUB path and VEMC ELR programming.

Dependencies: intended for variant-aware PMIC/regulator code after chip identification.

Integration role: allows shared driver logic to target MT6359P-specific register placements without open-coded address differences.

Risks: the file duplicates many concepts from MT6359 with shifted offsets, so wrong-header use would silently program the wrong registers. Some macros only provide address aliases without explicit masks/shifts, so callers must know when defaults from sibling logic still apply. The unlock/key path is safety-critical if writes are gated by trap state.

Study notes: many register names mirror MT6359 exactly but at different addresses, which makes side-by-side diffing the best way to understand what changed. The explicit chip version constant is the entry point for that branching.

## `sources/bpf-next/include/linux/mfd/mt6397/core.h`
Purpose: common MFD core definitions for older MediaTek PMICs and the shared chip container used across multiple families.

Important symbols/configuration: `enum chip_id` covers MT6323/6328/6331/6332/6357/6358/6359/6366/6391/6397, so this header spans more than one exact chip. `enum mt6397_irq_numbers` defines a flat 32-source legacy interrupt space. `struct mt6397_chip` is the central runtime object: device/regmap pointers, PM notifier, parent IRQ, IRQ domain, lock, interrupt masks/status arrays, top-level register arrays, detected chip ID, and a generic `irq_data` pointer. The prototypes `mt6358_irq_init()` and `mt6397_irq_init()` show that newer and older IRQ models are both hung off this shared core.

Dependencies: includes mutex and notifier APIs; relies on external definitions for `struct device`, `struct regmap`, and `struct irq_domain`.

Integration role: this is the glue object passed among MediaTek MFD subdrivers. It centralizes shared state and allows family-specific IRQ implementations to coexist.

Risks: `void *irq_data` is intentionally generic but weakly typed. The same struct serving many chip families increases the chance of feature checks depending on `chip_id` elsewhere. Fixed-size interrupt arrays encode hardware layout assumptions into the core ABI.

Study notes: this header is the family hub. The newer `mt6358`/`mt6359` headers specialize IRQ layout, but they still fit into this common `mt6397_chip` ownership model.

## `sources/bpf-next/include/linux/mfd/mt6397/registers.h`
Purpose: large register map for the MT6397 PMIC and related legacy blocks.

Important symbols/configuration: the file starts with top-level clock/reset/status/interrupt registers, then exposes efuse output windows, buck regulator blocks, digital and analog LDO blocks, speaker control, and audio codec/ADC/ZCD/NCP registers. Naming is mostly sequential `*_CON<n>` register series with 16-bit spacing.

Dependencies: downstream PMIC, audio, regulator, and other functional drivers use these offsets directly.

Integration role: hardware register ABI for the legacy MT6397 family. It is the address database backing the core and subsystem drivers.

Risks: the file provides addresses but almost no semantic field-level metadata, so consumers need separate knowledge for bit meanings. The sequential naming invites index-based mental models, but behavior is not encoded here. It is also easy to confuse top-level interrupt/status registers with per-block control windows because everything shares the `*_CON*` style.

Study notes: key regions are easy to spot by address bands: top/system around `0x0100`, efuse around `0x01c4`, bucks around `0x0200`, LDOs around `0x0400`, speaker around `0x0600`, and audio codec logic around `0x0700`.

## `sources/bpf-next/include/linux/mfd/mt6397/rtc.h`
Purpose: shared RTC register definitions, bitfields, timing constants, and per-device state for MediaTek PMIC RTC support.

Important symbols/configuration: register offsets such as `RTC_BBPU`, `RTC_IRQ_STA`, `RTC_IRQ_EN`, `RTC_TC_SEC`, `RTC_AL_SEC`, and `RTC_PDN2` are relative to an RTC base address. Bit definitions include busy status, key values, alarm/low-power flags, and power-on alarm state. `RTC_WRTGR_MT6358`, `RTC_WRTGR_MT6397`, and `RTC_WRTGR_MT6323` capture per-chip write-trigger offset differences. `RTC_OFFSET_*` constants define positional indexing across consecutive time registers. `MTK_RTC_POLL_DELAY_US` and `MTK_RTC_POLL_TIMEOUT` define the BBPU polling behavior. `struct mtk_rtc_data` carries the per-chip write-trigger register, and `struct mt6397_rtc` carries runtime state.

Dependencies: uses jiffies/HZ conversion, mutex, regmap, and Linux RTC core types.

Integration role: this header abstracts the common RTC programming model while allowing chip-specific base address and `wrtgr` offset injection.

Risks: all offsets are relative, so callers must always add `addr_base` correctly. The month/year/time masks encode hardware field widths directly, so generic date conversion code must respect them. Poll timeout depends on kernel `HZ`, not a fixed wall-clock constant.

Study notes: the `RTC_OFFSET_*` sequence strongly suggests implementation code iterates over consecutive registers instead of using fully separate symbolic accesses.

## `sources/bpf-next/include/linux/mfd/mxs-lradc.h`
Purpose: register and runtime definitions for the Freescale/NXP MXS low-resolution ADC block, including touchscreen and touch-button multiplexing.

Important symbols/configuration: register offsets and bitfield builders cover control (`LRADC_CTRL0/1/2/4`), status, channel data (`LRADC_CH(n)`), and delay-engine programming (`LRADC_DELAY(n)`). Capacity constants describe delay channels, mapped channels, and total channels. `CHAN_MASK_TOUCHBUTTON`, `CHAN_MASK_TOUCHSCREEN_4WIRE`, and `CHAN_MASK_TOUCHSCREEN_5WIRE` encode which ADC channels become unavailable when special touch modes are active. `enum mxs_lradc_id` distinguishes IMX23 vs IMX28 behavior, `enum mxs_lradc_ts_wires` captures touchscreen wiring, `struct mxs_lradc` stores runtime mode, and `mxs_lradc_irq_mask()` returns SoC-specific IRQ masks.

Dependencies: includes bitops, I/O helpers, and `stmp_device.h`. The runtime struct references a `struct clk *`.

Integration role: shared hardware contract for MFD child drivers that use the LRADC block for generic sampling, buffered capture, or touch input.

Risks: several macros use raw shifts and unvalidated channel numbers, so callers must bound-check indices. The channel-sharing policy is documented in comments rather than enforced by types. `mxs_lradc_irq_mask()` returns `0` for unknown SoC IDs, which is safe but easy to miss if initialization is wrong.

Study notes: the delay engine runs at `2000 Hz`, so timing conversions are not register-native milliseconds. The long comment about shared channels is central to correct use of the block.

## `sources/bpf-next/include/linux/mfd/nct6694.h`
Purpose: USB protocol and core device definitions for the Nuvoton NCT6694 MFD.

Important symbols/configuration: USB identity and endpoint constants (`VENDOR_ID`, `PRODUCT_ID`, `INT_IN_EP`, `BULK_IN_EP`, `BULK_OUT_EP`), host-control flags (`HCTRL_SET`/`GET`), and `NCT6694_URB_TIMEOUT`. `enum nct6694_irq_id` exposes GPIO, CAN, and RTC interrupt lines. `enum nct6694_response_err_status` defines protocol-level completion/error statuses. `struct nct6694_cmd_header` and `struct nct6694_response_header` are `__packed` wire formats, wrapped by `union nct6694_usb_msg`. `struct nct6694` holds the shared device state, ID allocators, IRQ domain, transport buffers, URB, USB device pointer, and software interrupt enable bitmap. Read/write helper prototypes expose the transport API.

Dependencies: visible types imply integration with USB core, IRQ domains, IDA, locking primitives, and little-endian helpers.

Integration role: this header defines the byte-level transport ABI and the shared parent object used by NCT6694 child functions.

Risks: the packed structures are byte-exact protocol objects, so alignment and endianness handling matter. `BULK_IN_EP` is defined as `0x02`, which lacks the USB IN direction bit and therefore deserves verification against the actual protocol/descriptor usage. The `irq_enable` bitmap is an internal software contract that must stay synchronized with the domain mapping.

Study notes: the command header supports both register-offset and command-selector addressing through a packed union, which hints at multiple message classes over one transport.

## `sources/bpf-next/include/linux/mfd/ntxec.h`
Purpose: minimal shared definitions for the Netronix embedded controller.

Important symbols/configuration: `struct ntxec` just carries `device` and `regmap` pointers. `ntxec_reg8()` is the notable helper: it converts an 8-bit register payload into the high byte of a 16-bit big-endian transport word. The three `NTXEC_VERSION_*` macros name known firmware versions and the devices/features they were seen with.

Dependencies: only `linux/types.h` is included; `struct device` and `struct regmap` are forward-declared.

Integration role: this is a tiny cross-driver helper header for EC-backed MFD clients, especially around mixed-width register access and firmware quirk matching.

Risks: `ntxec_reg8()` is only correct for the specific “8 significant bits in the first transmitted byte” register class described in the comment. Applying it to actual 16-bit registers or little-endian data would corrupt accesses.

Study notes: the header deliberately avoids exposing a full register map. Version constants are likely the main basis for model/feature branching.

## `sources/bpf-next/include/linux/mfd/ocelot.h`
Purpose: helper functions for obtaining a `regmap` from platform resources in either standalone MMIO mode or MFD-child mode.

Important symbols/configuration: `ocelot_regmap_from_resource_optional()` first tries an `IORESOURCE_MEM` region, maps it with `devm_ioremap_resource()`, and creates an MMIO regmap. If no memory resource exists and the device has a parent, it falls back to `IORESOURCE_REG` and fetches a named regmap from the parent with `dev_get_regmap()`. `ocelot_regmap_from_resource()` wraps the optional form and converts absence into `ERR_PTR(-ENOENT)`.

Dependencies: platform device, resource, regmap, error-pointer, and MMIO resource APIs.

Integration role: this lets child drivers work in both direct-platform and MFD-parented configurations without duplicating resource-acquisition logic.

Risks: the optional helper intentionally suppresses noisy “invalid resource” logging, which is useful for fallback but can hide misdescribed resources if the caller ignores `NULL`. The fallback path depends on the parent already having registered a regmap under the resource name.

Study notes: the distinction between `IORESOURCE_MEM` and `IORESOURCE_REG` is the key design point. This header is about deployment flexibility, not hardware behavior.
