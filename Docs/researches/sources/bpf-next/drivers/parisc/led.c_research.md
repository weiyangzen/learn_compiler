# Research: sources/bpf-next/drivers/parisc/led.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parisc/led.c`
- Purpose: chassis LED/LCD support for PA-RISC systems, plus Linux LED-class exposure for board LEDs.
- Important symbols/config:
  `lcd_info` caches firmware or fallback LCD geometry and command bytes.
  `led_ASP_driver()`, `led_LASI_driver()`, and `led_LCD_driver()` are backend writers for different hardware styles.
  `lcd_print()` buffers text and `lcd_print_now()` pushes it to LCD hardware.
  `register_led_driver()` selects the backend and registers the platform LED driver plus reboot notifier.
  `early_led_init()` queries PDC chassis info, with KittyHawk-specific fallback defaults.
  `startup_leds()` registers the synthetic `platform-leds` device so LED classdevs appear.
- Dependencies:
  PDC chassis-info firmware call, low-level GSC MMIO helpers, LED subsystem, reboot notifier, platform bus.
- Integration role: bridges PA-RISC firmware/hardware-specific LED/LCD control into generic Linux LED triggers such as `tx`, `rx`, `disk-activity`, `heartbeat`, and `panic`.
- Risks:
  global mutable state (`lastleds`, `lcd_text`, `led_func_ptr`) with no locking;
  backend registration is one-shot and assumes a single chassis display;
  direct register writes with microsecond delays mean timing-sensitive behavior.
- Study notes:
  the LED class integration is structurally separate from the firmware detection path;
  LCD-only systems bypass LED logic and print immediately;
  reboot notifier only updates display text, it does not explicitly disable LED updates.
