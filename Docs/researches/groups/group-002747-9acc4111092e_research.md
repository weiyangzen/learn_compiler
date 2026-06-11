## `sources/bpf-next/drivers/net/wireless/ath/ath5k/dma.c`
- Purpose: low-level DMA and interrupt-mask control for ath5k; it starts/stops RX/TX DMA, manages descriptor pointers, maps hardware ISR state into driver interrupt bits, and initializes/stops the DMA block.
- Important symbols: `ath5k_hw_start_rx_dma`, `ath5k_hw_stop_rx_dma`, `ath5k_hw_start_tx_dma`, `ath5k_hw_stop_tx_dma`, `ath5k_hw_{get,set}_{rxdp,txdp}`, `ath5k_hw_get_isr`, `ath5k_hw_set_imr`, `ath5k_hw_update_tx_triglevel`, `ath5k_hw_dma_{init,stop}`.
- Configuration split is hardware-generation specific: AR5210 uses `AR5K_CR`, `AR5K_BSR`, and two non-QCU TX descriptor registers; newer chips use QCU/DCU registers, per-queue enable/disable, `PISR/SISR*`, and quiet/early-termination mechanisms when queues do not drain.
- Dependencies: `ath5k.h` state (`ah_version`, `ah_txq`, `ah_imr`, queue counts, MAC revision), `reg.h` register macros/bitfields, and debug helpers. It also assumes queue setup for newer chips is handled elsewhere (`qcu.c` per comments).
- Integration role: this is the hardware-facing backend for higher TX/RX paths. Descriptor ownership, queue liveness, and interrupt delivery all pass through here before mac80211-visible work runs.
- Risks: stop paths poll with bounded waits and can return `-EBUSY`; queue stop on AR5210 has a suspicious beacon/CAB branch (`TXD1 & ~TXD1`) and an explicit “XXX Fix me”; `ath5k_hw_get_isr` relies on careful write-to-clear ordering to avoid losing interrupt causes; `ath5k_hw_update_tx_triglevel` temporarily disables global interrupts and must restore the previous mask correctly.
- Study notes: focus on the AR5210 vs QCU/DCU bifurcation, the `pisr_clear` logic that avoids clearing SISR-derived events too early, and the quiet-mechanism fallback for stuck pending frames on later MACs.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/eeprom.c`
- Purpose: parses EEPROM/NVRAM calibration and capability data into `ah->ah_capabilities.cap_eeprom`, including headers, per-mode RF settings, power-calibration curves, regulatory edge limits, and spur-channel data.
- Important symbols: `ath5k_eeprom_init`, `ath5k_eeprom_detach`, `ath5k_eeprom_mode_from_channel`, plus major helpers `ath5k_eeprom_init_header`, `ath5k_eeprom_init_modes`, `ath5k_eeprom_read_pcal_info`, `ath5k_eeprom_read_ctl_info`, `ath5k_eeprom_read_spur_chans`, and the three calibration readers/converters for RF5111/RF5112/RF2413 EEPROM maps.
- Configuration logic is heavily version- and map-dependent: EEPROM version gates offsets, field encodings, defaults, and feature presence; `AR5K_EEPROM_EEMAP(ee_misc0)` selects which calibration format parser to use; some older versions override decoded values with hardcoded defaults.
- Dependencies: `ath5k.h` hardware state, `eeprom.h` offset/field macros and data structures, `reg.h` bit helpers, and kernel allocation (`kcalloc`, `kfree`, `kzalloc_objs`). Reads are abstracted through `AR5K_EEPROM_READ*`, which depend on bus-specific NVRAM access.
- Integration role: this file produces the calibration dataset consumed later by reset/init/radio/txpower code. It also populates EEPROM-derived capabilities like rfkill GPIO polarity, serdes presence, turbo power, target rate powers, and antenna switch tables.
- Risks: many parsers unpack tightly packed bitfields with version-specific layouts, so off-by-one/offset mistakes would silently corrupt RF calibration; checksum validation has a “fail safe” size cap but still trusts many EEPROM contents; dynamic `pd_curves` allocation requires `ath5k_eeprom_detach` cleanup; older malformed EEPROMs are explicitly expected.
- Study notes: track the conversion pipeline from raw packed EEPROM words to generic `pd_curves`; `ath5k_eeprom_bin2freq` and section-offset calculations are central to understanding all mode-specific data; note that 2413 calibration sections are variable-layout and depend on supported modes.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/eeprom.h`
- Purpose: defines EEPROM layout constants, version gates, packed-field extract macros, calibration sizes, and the core in-memory structs used by `eeprom.c`.
- Important symbols: offset/version macros like `AR5K_EEPROM_VERSION_*`, `AR5K_EEPROM_MODES_*`, `AR5K_EEPROM_GROUP*`, `AR5K_EEPROM_TARGET_PWRSTART`, read helpers `AR5K_EEPROM_READ` and `AR5K_EEPROM_READ_HDR`, and structs `ath5k_eeprom_info`, `ath5k_chan_pcal_info*`, `ath5k_pdgain_info`, `ath5k_rate_pcal_info`, `ath5k_edge_power`.
- Configuration content: this header encodes the ABI between raw EEPROM storage and the parser. It documents per-version format shifts, per-mode counts, calibration-point counts, CTL/spur layout, and mode enums used throughout ath5k.
- Dependencies: assumes `ath5k_hw_nvram_read` exists, uses kernel scalar types and boolean fields, and is consumed directly by EEPROM parsing and any later code reading `cap_eeprom`.
- Integration role: this is the schema for ath5k EEPROM handling. The macros determine every offset and bitfield extraction; the structs hold the fully decoded calibration state for radio init and txpower logic.
- Risks: several comments acknowledge uncertain or historical quirks, for example `AR5K_EEPROM_VERSION_4_7` being `0x3007` with “4007 ?”, mixed old/new field semantics, and different `ee_x_gain` interpretations across EEMAP versions. Any downstream consumer must honor those distinctions.
- Study notes: read this alongside `eeprom.c`; most of the complexity lives in versioned offsets and curve-size constants. The comments in `struct ath5k_eeprom_info` are unusually valuable because they explain semantic meaning, not just storage layout.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/gpio.c`
- Purpose: controls GPIO direction/state, GPIO interrupt setup for rfkill-like inputs, and hardware LED pin state on ath5k chips.
- Important symbols: `ath5k_hw_set_ledstate`, `ath5k_hw_set_gpio_input`, `ath5k_hw_set_gpio_output`, `ath5k_hw_get_gpio`, `ath5k_hw_set_gpio`, `ath5k_hw_set_gpio_intr`.
- Configuration split: LED handling differs for AR5210 versus newer chips through different `AR5K_PCICFG` bit usage; GPIO interrupts program `AR5K_GPIOCR` polarity/selection bits and then directly enable the GPIO interrupt bit in `AR5K_PIMR`.
- Dependencies: register helpers from `reg.h`, `ath5k.h` hardware state including `ah_imr`, and debug infrastructure indirectly via includes.
- Integration role: this is the hardware primitive layer used by higher LED management (`led.c`) and by rfkill interrupt wiring based on EEPROM-provided GPIO and polarity.
- Risks: `ath5k_hw_set_gpio_intr` mutates both register state and `ah->ah_imr`, but does not route through `ath5k_hw_set_imr`, so callers need consistent interrupt-mask handling; invalid GPIO indexes are rejected or return sentinel values, which callers must respect.
- Study notes: the code is compact; the main point to understand is that “LEDs” here means both dedicated LED pins and GPIO-backed LED lines used elsewhere.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/initvals.c`
- Purpose: stores and applies large chip/radio/mode-specific initial register tables used after reset to put MAC/PCU/PHY/RF blocks into a known-good state.
- Important symbols: data structs `ath5k_ini` and `ath5k_ini_mode`; large static tables such as `ar5210_ini`, `ar5211_ini`, `ar5212_ini_common_start`, per-radio tails like `rf5111_ini_mode_end`/`rf5413_ini_common_end`; execution helpers `ath5k_hw_ini_registers`, `ath5k_hw_ini_mode_registers`, `ath5k_hw_write_initvals`.
- Configuration logic: selection is driven by `ah->ah_version`, `ah->ah_radio`, and the requested driver mode. AR5212-family init is layered: mode-specific prelude, common block, radio-specific mode block, radio-specific common tail, then baseband gain table.
- Dependencies: relies on register names and bitfield helpers from `reg.h`, hardware identity from `ath5k.h`, and small waits via `AR5K_REG_WAIT`.
- Integration role: this file is the reset-time hardware programming database. Other runtime code assumes these defaults are in place before dynamic features like txpower, beaconing, DMA, and PCU configuration start modifying registers.
- Risks: correctness is table-driven and opaque; many literal register addresses and magic values are hardware-spec-derived, with a few explicit overrides for special radios (`RF2316`, `RF2317`); wrong table selection would misprogram the PHY/RF path in non-obvious ways.
- Study notes: treat this as declarative hardware firmware-in-C. The interesting executable logic is mostly the dispatch in `ath5k_hw_write_initvals`; the tables themselves are best studied by grouping them into MAC/PCU, PHY, and gain/power segments.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/led.c`
- Purpose: integrates ath5k with the Linux LED subsystem for software-controlled GPIO LEDs, using PCI subsystem IDs to choose board-specific LED pin/polarity.
- Important symbols: `ath5k_led_devices`, `ATH_LED`/`ATH_PIN`/`ATH_POLARITY`, `ath5k_led_enable`, `ath5k_led_off`, `ath5k_init_leds`, `ath5k_unregister_leds`, `ath5k_register_led`, `ath5k_led_brightness_set`.
- Configuration content: the PCI match table encodes laptop/vendor quirks by mapping subsystem IDs to a GPIO pin and active polarity. Registration creates separate `rx` and `tx` LED class devices with mac80211-provided triggers.
- Dependencies: Linux PCI and LED class APIs, `CONFIG_MAC80211_LEDS`, ath5k GPIO primitives from `gpio.c`, and `ath5k_hw` fields like `status`, `led_pin`, `led_on`, `rx_led`, `tx_led`.
- Integration role: higher-level user-visible LED behavior lives here, while actual GPIO operations are delegated to the hardware helpers. Probe/init code can call this to expose standardized LED triggers.
- Risks: behavior is only enabled for matched devices or explicitly marked software-LED cases; missing or incorrect PCI quirk entries mean no LED or inverted LED behavior; AHB builds skip PCI matching and therefore cannot use this path in the same way.
- Study notes: useful to distinguish from `gpio.c`: this file is policy and subsystem registration, not raw pin control.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/mac80211-ops.c`
- Purpose: defines the ath5k `ieee80211_ops` surface and bridges mac80211 callbacks into ath5k hardware/queue/beacon/filter/key logic.
- Important symbols: callback implementations `ath5k_tx`, `ath5k_add_interface`, `ath5k_remove_interface`, `ath5k_config`, `ath5k_bss_info_changed`, `ath5k_configure_filter`, `ath5k_set_key`, `ath5k_conf_tx`, `ath5k_get_survey`, `ath5k_set_coverage_class`, `ath5k_{set,get}_antenna`, `ath5k_{set,get}_ringparam`, and the exported `ath5k_hw_ops`.
- Configuration behavior: interface admission is constrained by beacon-buffer count and a one-IBSS-only rule; queue params map mac80211 `aifs/cw/txop` into `ath5k_txq_info`; RX filter logic merges mac80211 FIF flags, operating mode, and ath5k-specific multi-STA/AP behavior; encryption support depends on module params and hardware crypto caps.
- Dependencies: mac80211 core types/APIs, ath5k internals from `base.h` and `ath5k.h`, and many lower-level helpers from queue, beacon, PCU, key-cache, TSF, and survey/cycle-counter code not shown here.
- Integration role: this is the main upper boundary of the driver. It translates kernel wireless stack state changes into ath5k register/queue updates and manages driver bookkeeping across virtual interfaces.
- Risks: concurrency is split between `mutex_lock(&ah->lock)` for configuration and `spin_lock_bh(&ah->block)` for beacon updates; interface-mode restrictions are enforced in software and can reject valid-looking mac80211 requests; RX filter behavior includes pragmatic promiscuous-mode fallbacks for multi-STA ARP issues; key handling intentionally pushes some IV/MIC work back to the stack.
- Study notes: read this as the control-plane counterpart to DMA/PCU code. The `ath5k_hw_ops` table is the quickest map of implemented versus unsupported mac80211 features.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/pci.c`
- Purpose: provides the PCI transport/bus glue for ath5k, including device ID matching, MMIO mapping, EEPROM access over PCI registers, MAC-address extraction, power-management hooks, and driver probe/remove.
- Important symbols: `ath5k_pci_id_table`, `ath_pci_bus_ops`, `ath5k_pci_probe`, `ath5k_pci_remove`, `ath5k_pci_eeprom_read`, `ath5k_pci_eeprom_read_mac`, `ath5k_hw_read_srev`, and suspend/resume helpers.
- Configuration behavior: probe disables PCIe L0s ASPM, forces 32-bit DMA, repairs/sets cache line size and latency timer, disables `RETRY_TIMEOUT` at config offset `0x41`, requests BAR0, ioremaps it, allocates `ieee80211_hw`, then calls `ath5k_init_ah` with PCI-specific bus ops.
- Dependencies: Linux PCI/DMA/module APIs, common ath bus abstraction from `../ath.h`, ath5k core init/deinit routines, and register-level EEPROM protocol definitions from `reg.h`.
- Integration role: this is the entry point that makes the generic ath5k hardware logic usable on PCI devices. EEPROM reads and MAC extraction here back the higher-level EEPROM parser and identity setup.
- Risks: EEPROM access is polling-based with timeouts and generation-specific command sequences; only 32-bit DMA is supported; PCI config-space tweaks are hardcoded and important for stability/power; suspend/resume restores only a subset of PCI config and LED state, leaving full radio restart to other layers.
- Study notes: the `ath_bus_ops` abstraction is the key interface boundary. `ath5k_pci_eeprom_read` underpins the `AR5K_EEPROM_READ` macro used throughout `eeprom.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/pcu.c`
- Purpose: implements Protocol Control Unit behavior around frame timing, station/BSSID/multicast filtering, TSF and beacon timer control, MIB counter harvesting, opmode setup, and RX PCU enable/disable.
- Important symbols: `ath5k_hw_get_frame_duration`, `ath5k_hw_get_default_{slottime,sifs}`, `ath5k_hw_update_mib_counters`, `ath5k_hw_set_lladdr`, `ath5k_hw_set_bssid`, `ath5k_hw_set_bssid_mask`, `ath5k_hw_{get,set}_rx_filter`, `ath5k_hw_{get,set,reset}_tsf*`, `ath5k_hw_init_beacon_timers`, `ath5k_hw_check_beacon_timers`, `ath5k_hw_set_coverage_class`, `ath5k_hw_set_opmode`, `ath5k_hw_pcu_init`.
- Configuration behavior: timing calculations adapt to bandwidth modes (`default`, `40MHz`, `10MHz`, `5MHz`); ACK duration table programming for AR5212 can use either base-rate ACKs or `ack_rates_high`; opmode configuration differs across station/AP/IBSS/monitor and has AR5210-specific control-bit handling.
- Dependencies: uses mac80211 rate/channel definitions, unaligned access helpers, ath-common shared state (`macaddr`, `curbssid`, `curaid`, `bssidmask`), and numerous register macros from `reg.h`.
- Integration role: this is the central PCU programming layer used by reset/config/beacon/mac80211 paths. It translates driver mode and association state into concrete PCU registers and timer state.
- Risks: TSF reads require retry logic to avoid torn upper/lower values; beacon timers can drift badly in IBSS after TSF jumps, and the file carries explicit validation/workaround logic; RX filter programming has hardware quirks, including AR5210 using promiscuous mode to surface radar events; coverage-class changes must keep slot/SIFS/ACK/CTS timing coherent.
- Study notes: the most instructive pieces are the timing model and beacon-timer commentary. The long explanation around `ath5k_hw_check_beacon_timers` captures real hardware behavior and why higher-level IBSS bugs can emerge from timer skew.
