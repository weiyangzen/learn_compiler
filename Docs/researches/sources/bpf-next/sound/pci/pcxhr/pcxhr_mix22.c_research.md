# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr_mix22.c

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_mix22.c`
- Purpose: HR22/stereo-board-specific low-level hardware and mixer support, bypassing some generic DSP-register paths to program AKM codec, GPIO/GPO, microphone, phantom power, and stereo-board clocking.
- Important symbols:
  - HR22 register definitions on DSP port 2: `PCXHR_XLX_*`, `PCXHR_DSP_RESET`, bitfields for clock source, GPIO, mic, and phantom power.
  - `g_hr222_p_level[]`: nonlinear lookup translating logical playback volume steps to AKM codec programming values.
  - `hr222_sub_init()`, `hr222_sub_set_clock()`, `hr222_get_external_clock()`: HR22-specific init and clock handling.
  - Analog/mic helpers: `hr222_set_hw_playback_level()`, `hr222_set_hw_capture_level()`, `hr222_update_analog_audio_level()`, `hr222_micro_boost()`, `hr222_phantom_power()`.
  - IEC958 and source-selection helpers: `hr222_set_audio_source()`, `hr222_iec958_capture_byte()`, `hr222_iec958_update_byte()`.
  - ALSA mic controls: `hr222_add_mic_controls()` and related `*_info/get/put`.
- Dependencies/integration:
  - Consumed by generic driver/mixer when `mgr->is_hr_stereo` is true.
  - Shares `pcxhr_mgr` state such as `xlx_cfg`, `xlx_selmic`, `dsp_reset`, `board_has_aes1`, and `board_has_mic`.
- Risks:
  - Hardware register access is byte-oriented and stateful; `xlx_cfg`/`xlx_selmic` shadows must stay accurate.
  - Volume mapping is table-driven and intentionally approximate; any change to user-visible step definitions needs coordinated TLV/value handling.
  - `hr222_set_audio_source()` mutates capture mute state indirectly via source selection; subtle UX or routing regressions are possible.
- Study notes:
  - HR22 boards are effectively a separate hardware backend sharing only the broad ALSA/DSP scaffolding with generic PCXHR boards.
  - External clock frequency is measured from hardware ticks and then bucketed into nominal rates, unlike generic boards which read decoded status values.
