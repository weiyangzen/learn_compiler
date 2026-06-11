# Research: sources/bpf-next/drivers/leds/leds-cros_ec.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-cros_ec.c`
Purpose: ChromeOS EC multicolor LED driver that maps EC LED IDs/colors onto Linux multicolor LEDs and a hardware trigger. Key symbols are the ID/color translation tables, `cros_ec_led_send_cmd()` for `EC_CMD_LED_CONTROL`, `cros_ec_led_probe_one()` for capability discovery, and the `chromeos-auto` trigger that switches control back to EC auto mode. Dependencies are the ChromeOS EC protocol layer, `led_classdev_mc`, and platform parent data (`struct cros_ec_dev`). Integration role: probes each EC LED ID dynamically and registers only supported LEDs; risks include assuming uniform per-color brightness ranges for multicolor LEDs and silently skipping LEDs when EC reports `-EINVAL`.
