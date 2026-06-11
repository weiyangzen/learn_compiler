# Research: sources/bpf-next/sound/soc/codecs/mt6359-accdet.c

Source group: `group-004296-f6b098fe8918`
Grouped report: `Docs/researches/groups/group-004296-f6b098fe8918_research.md`

## `sources/bpf-next/sound/soc/codecs/mt6359-accdet.c`

- Purpose: MT6359 accessory detection driver for headset insertion/removal and button reporting. It configures PMIC ACCDET/EINT hardware, translates IRQ state into ALSA jack events, and manages debounce / analog-digital detection modes.
- Important symbols:
  - Capability bitmask defines feature combinations such as `ACCDET_PMIC_EINT_IRQ`, `ACCDET_PMIC_EINT0/1`, `ACCDET_THREE_KEY`, `ACCDET_FOUR_KEY`, and discharge/eint variants.
  - `accdet_set_debounce()`: central helper mapping logical states to debounce register programming.
  - EINT tuning helpers:
    - `adjust_eint_analog_setting()`
    - `adjust_eint_digital_setting()`
    - `recover_eint_analog_setting()`
    - `recover_eint_digital_setting()`
    - `recover_eint_setting()`
  - Jack-detect flow:
    - `mt6359_accdet_jd_setting()` adjusts hardware on plug state transition.
    - `mt6359_accdet_recover_jd_setting()` resets ACCDET state after plug-out.
    - `check_jack_btn_type()` decodes hardware FSM state into headphone/headset/button states.
    - `check_button()` maps calibrated voltage thresholds to button IDs.
    - `mt6359_accdet_jack_report()` reports through `snd_soc_jack_report()`.
  - Async execution:
    - `mt6359_accdet_irq()` acknowledges ACCDET/EINT interrupts, snapshots state, and queues work.
    - `mt6359_accdet_work()` handles accessory/button state transitions.
    - `mt6359_accdet_jd_work()` handles plug-in/plug-out side effects.
  - Public integration hook: `mt6359_accdet_enable_jack_detect()` associates an ALSA jack and key mappings.
- Configuration and dependencies:
  - DT child node `"accdet"` under the parent device node.
  - Visible DT properties include `mediatek,mic-vol`, `plugout-debounce`, `mic-mode`, `pwm-deb-setting`, `eint-level-pol`, `eint-use-ap`, `eint-detect-mode`, `eint-num`, `eint-trig-mode`, `eint-use-ext-res`, `eint-comp-vth`, `key-mode`, `three-key-thr`, `four-key-thr`, `tri-key-cdd-thr`.
  - Depends on regmap, workqueues, threaded IRQs, ALSA jack reporting, and register/type definitions from `mt6359-accdet.h` and `mt6359.h`.
- Integration role:
  - Platform driver `"pmic-codec-accdet"` registers an ASoC component with no DAI; its job is jack detection, not audio streaming.
  - It obtains IRQs from platform resources: main ACCDET IRQ plus optional EINT0/EINT1 IRQ depending on capabilities.
  - Other codec/machine code can call `mt6359_accdet_enable_jack_detect()` to bind ALSA jack reporting.
- Risks:
  - Behavior is heavily DT-driven; invalid debounce/threshold values can produce unstable detection with little local validation.
  - Interrupt handling mixes state clearing, polling, and queued work; missed or repeated IRQ acks could cause duplicate or lost events.
  - `cali_voltage` is used for button classification in this file, but no visible update path exists here; that dependency lives elsewhere.
  - Workqueues are created manually; there is no visible remove path for destroying them in this subset.
  - Capability branching assumes mutually exclusive EINT0/EINT1 in many paths.
- Study notes:
  - The core model is a two-stage FSM: EINT detects physical plug transitions; ACCDET then refines headphone vs headset vs button press.
  - Follow `parse_dt()` first to understand which capability bits and thresholds can be active, then trace `irq -> workqueue -> jack_report`.
  - Many magic register operations are mode-specific workarounds for PMIC electrical behavior rather than generic jack logic.
