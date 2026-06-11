## `sources/bpf-next/sound/soc/codecs/cs35l33.c`
This is the full ASoC codec driver for the CS35L33 smart amplifier on I2C. It binds power, GPIO reset, regmap, DAPM widgets/routes, DAI ops, runtime PM, DT parsing, and interrupt handling into one component registration path.

Key symbols are `struct cs35l33_private`, the reg defaults/patch tables, DAPM event handlers (`cs35l33_spkrdrv_event`, `cs35l33_sdin_event`, `cs35l33_sdout_event`), DAI ops (`set_fmt`, `hw_params`, `set_tdm_slot`, `set_tristate`), runtime PM callbacks, and `cs35l33_irq_thread`. Configuration comes from `cs35l33_pdata` plus DT properties like `cirrus,boost-ctl`, `cirrus,ramp-rate`, `cirrus,boost-ipk`, `cirrus,imon-adc-scale`, and the child node `cirrus,hg-algo`.

Dependencies are standard ASoC/regmap/regulator/GPIO/OF/I2C subsystems plus Cirrus helpers from `cirrus_legacy.h` and public pdata definitions from `<sound/cs35l33.h>`. Integration role is “chip-specific policy”: it translates machine-driver DAI setup and DT policy into CS35L33 register writes and dynamic DAPM route changes for monitor paths. Risks/study notes: many `regmap_*` writes ignore return codes; runtime PM `pm_runtime_get_sync()` return is unchecked; TDM slot programming mutates routes dynamically and is easy to misread; boost current validation is strict and unit-based; calibration state is cached in `amp_cal` and must be understood with suspend/IRQ error flows.

## `sources/bpf-next/sound/soc/codecs/cs35l33.h`
This header is the CS35L33 register and bitfield map used by the driver. It defines the chip ID, 8-bit register addresses, clock constants, interrupt bits, power bits, TDM slot fields, and PCM format/rate capability macros.

Important symbols include register IDs such as `CS35L33_PWRCTL1`, `CS35L33_CLK_CTL`, `CS35L33_TX_*`, `CS35L33_RX_AUD`, and masks/shifts like `CS35L33_MCLKDIV2`, `CS35L33_MS_MASK`, `CS35L33_X_STATE`, `CS35L33_AUDIN_RX_DEPTH`, and interrupt/release bits. It is the ABI boundary between the C driver and hardware programming model.

Dependencies are ALSA PCM format/rate macros and the external platform-data struct declared in `<sound/cs35l33.h>`. Integration role is purely definitional: all regmap access in `cs35l33.c` depends on these names matching the silicon spec. Risks/study notes: some mask names are broad and overloaded (`CS35L33_X_LOC`, `CS35L33_ADSP_FS`), so call sites matter; the header does not encode value validity ranges, so validation is mostly in the `.c` file.

## `sources/bpf-next/sound/soc/codecs/cs35l34.c`
This is the CS35L34 ASoC I2C codec driver. It performs device bring-up, exposes mixer controls and DAPM graph, handles runtime PM, parses OF platform data, supports I2S/TDM paths, and reacts to protection/boost interrupts.

Core symbols are `struct cs35l34_private`, reg defaults plus regmap callbacks, DAPM event handlers (`cs35l34_sdin_event`, `cs35l34_main_amp_event`, `cs35l34_mclk_event`), DAI ops (`set_fmt`, `hw_params`, `set_sysclk`, `set_tdm_slot`, `set_tristate`), OF parser `cs35l34_handle_of_data`, IRQ thread `cs35l34_irq_thread`, and component probe `cs35l34_probe`. DT-exposed configuration includes boost voltage/current/inductor and booleans such as `cirrus,aif-half-drv`, `cirrus,digsft-disable`, `cirrus,gain-zc-disable`, `cirrus,amp-inv`.

Dependencies are ASoC, regmap, runtime PM, regulator bulk APIs, GPIO reset, OF, and `cirrus_legacy.h` for device-ID reads. Integration role is similar to `cs35l33.c` but with a broader boost/class-H path and explicit external clock DAPM supply. Risks/study notes: power-down completion is polled in `cs35l34_mclk_event` and may fail silently beyond a log; many writes ignore errors; `tdm_mode` is only set from `set_tdm_slot`, so TDM behavior depends on call ordering; slot-to-monitor mapping in `set_tdm_slot` is non-obvious and worth tracing carefully.

## `sources/bpf-next/sound/soc/codecs/cs35l34.h`
This header defines the CS35L34 hardware register map and bit encodings. It provides the address space, power/clock bits, TDM slot controls, interrupt masks/status flags, protection release bits, and PCM capabilities used by the driver.

Important symbols include `CS35L34_CHIP_ID`, `CS35L34_*_STATUS`, `CS35L34_*_MASK`, `CS35L34_TDM_TX_CTL_*`, `CS35L34_TDM_RX_CTL_1_AUDIN`, and format/rate capability macros. Bitfields such as `CS35L34_MCLK_DIV`, `CS35L34_ADSP_RATE`, `CS35L34_BST_CVTL_MASK`, and `CS35L34_X_STATE/X_LOC` are the main programming interface.

Dependencies are ALSA rate/format macros and the public platform-data type from `<sound/cs35l34.h>`. Integration role is definitional and shared across probe, stream setup, and IRQ code. Risks/study notes: a few names are easy to confuse because both mask and status namespaces reuse similar suffixes; `CS35L34_M_VBSTMON_OVFL_SHIFT` shares shift value `1` with `VPMON`, which may deserve spec cross-check if behavior ever looks wrong.

## `sources/bpf-next/sound/soc/codecs/cs35l35.c`
This file is the CS35L35 ASoC codec driver for both PCM/I2S and PDM playback paths. It covers probe-time errata patching, reset/IRQ handling, DAPM power sequencing, clock/rate configuration, monitor-slot routing, and large DT-driven tuning for boost, class-H, stereo/advisory, and monitor formatting.

Important pieces are `struct cs35l35_private`, `cs35l35_reset`, `cs35l35_wait_for_pdn` with completion-based shutdown synchronization, DAPM event handlers (`cs35l35_sdin_event`, `cs35l35_main_amp_event`), dual DAI definitions (`cs35l35-pcm`, `cs35l35-pdm`), clock tables in `cs35l35_clk_ctl`, OF parser `cs35l35_handle_of_data`, errata patch table `cs35l35_errata_patch`, and the large component probe that maps pdata into registers. The driver supports stereo/advisory mode, monitor output framing, PDM/I2S switching, and shared/external boost options.

Dependencies are ASoC, regmap, regulator/GPIO/I2C, completions, OF, and `cirrus_legacy.h`. Integration role is richer than the earlier drivers: machine drivers can pick between PCM and PDM DAIs, feed sysclk/source separately, and rely on DT for monitor routing and class-H tuning. Risks/study notes: shared-reset handling is subtle because probe accepts a busy/absent reset line but helper paths still call `cs35l35_reset()` and later GPIO setters unconditionally; OF parsing uses the `CS35L35_VALID_PDATA` high-bit sentinel, so zero can mean “valid zero” only if tagged; there is a duplicate read of `cirrus,classh-bst-max-limit`, suggesting copy/paste redundancy.

## `sources/bpf-next/sound/soc/codecs/cs35l35.h`
This header defines the CS35L35 register space, bitfields, formats, interrupt masks, and the private driver struct plus supply-name array. Unlike the earlier headers, it also exposes driver-private state layout used directly by `cs35l35.c`.

Important symbols are register IDs from `CS35L35_DEVID_AB` through `CS35L35_OTP_TRIM_STATUS`, serial-port configuration masks (`CS35L35_MS_MASK`, `CS35L35_CLK_SOURCE_*`, `CS35L35_SP_SCLKS_*`), boost/class-H masks, interrupt critical-mask constants, and `struct cs35l35_private`. `cs35l35_supplies[]` hardcodes the regulator names `VA` and `VP`.

Dependencies include ALSA PCM format macros, regulator/GPIO/completion types, and public pdata definitions from `<sound/cs35l35.h>`. Integration role is both hardware ABI and internal driver contract. Risks/study notes: because private struct and supply array live in the header, refactors must keep this header synchronized with the `.c` file; several masks encode raw shifted values rather than abstract enums, so consumers must write carefully.

## `sources/bpf-next/sound/soc/codecs/cs35l36.c`
This is the CS35L36 ASoC I2C codec driver for a newer 32-bit register-map device with PLL, PAC microcontroller patching, VPBR tuning, richer interrupt space, and multi-source ASP TX monitoring. It is the most complex file in this set.

Key symbols are `struct cs35l36_private`, the large 32-bit reg-default table, regmap access policy functions, user controls including `LDM Select`, DAPM events (`cs35l36_main_amp_event`, `cs35l36_boost_event`), ASP TX source muxes, DAI ops (`set_fmt`, `hw_params`, `set_sysclk`), PLL config table `cs35l36_pll_sysclk`, OF parser `cs35l36_handle_of_data`, PAC routine `cs35l36_pac`, VPBR applier, A0/B0 errata patches, and `cs35l36_irq`. DT config covers boost voltage/current/select, DCM mode, polarity inversions, IRQ pad settings, inductor, multi-amp mode, temperature threshold, and nested `cirrus,vpbr-config`.

Dependencies are ASoC, regmap with 32-bit/stride-4 registers, regulator/GPIO/IRQ/I2C/OF subsystems, and public pdata from `<sound/cs35l36.h>`. Integration role is a full silicon-policy driver: it differentiates A0 vs B0, L36 vs L37 voltage variants, sets chip IRQ polarity from the Linux IRQ trigger type, and optionally patches internal PAC program memory. Risks/study notes: many “magic” errata/PAC writes are opaque and silicon-revision-sensitive; several hidden-register sequences require test-key unlock/lock discipline; pdata fields sometimes use sentinel-tagged values and sometimes plain booleans/ints, so “zero means unset” is not uniform; one call site uses `CS35L35_BSTCVRT_CTL_MASK`/`_SEL_MASK` macros from the header, a naming inconsistency worth tracking.

## `sources/bpf-next/sound/soc/codecs/cs35l36.h`
This header is the full 32-bit register and bitfield definition set for CS35L36/L37. It declares the wide register map, PAC memory window, PLL/ASP/boost/class-H/interrupt masks, variant IDs, VPBR field encodings, errata helper constants, and the external PAC patch symbol.

Important symbols include the top-level register addresses (`CS35L36_*`), PLL/clock source enums (`CS35L36_PLLSRC_*`), ASP slot/format masks, boost and protection-release masks, interrupt default/reset masks, variant/revision IDs (`CS35L36_REV_A0`, `CS35L36_REV_B0`, `CS35L36_12V_L37`, `CS35L36_10V_L36`), and format capability macros `CS35L36_RX_FORMATS` / `CS35L36_TX_FORMATS`. It also exposes PAC-related constants used by the B0 patch flow.

Dependencies are regmap and ALSA format macros, plus public platform-data structures from `<sound/cs35l36.h>`. Integration role is central: every register transaction and most runtime branching in `cs35l36.c` relies on this header. Risks/study notes: the namespace mixes true CS35L36 names with a couple `CS35L35_*`-prefixed mask macros; the file contains many raw hardware constants with little semantic grouping, so study is easier if done by block (clocking, ASP, boost, interrupts, PAC) rather than linearly.

## `sources/bpf-next/sound/soc/codecs/cs35l41-i2c.c`
This is a thin transport wrapper that binds the shared CS35L41 core driver onto I2C. It allocates the private state, creates the I2C regmap, passes optional platform data to `cs35l41_probe()`, and forwards remove/PM/device-match plumbing.

Important symbols are the I2C ID table accepting `"cs35l40"`, `"cs35l41"`, `"cs35l51"`, `"cs35l53"`, the OF match table for `cs35l40`/`cs35l41`, the ACPI ID `CSC3541`, and probe/remove shims around `cs35l41_probe()` / `cs35l41_remove()`. The only configuration chosen locally is `cs35l41_regmap_i2c`.

Dependencies are the shared `cs35l41.h` core implementation and Linux I2C/OF/ACPI/module infrastructure. Integration role is bus-specific glue: all codec behavior lives elsewhere, while this file just instantiates the shared driver on I2C and exports matching tables. Risks/study notes: support for `cs35l51`/`cs35l53` appears only in the I2C ID table here, so any behavioral differences must be handled in the shared core, not this wrapper.
