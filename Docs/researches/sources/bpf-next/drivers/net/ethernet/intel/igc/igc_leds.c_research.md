# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_leds.c

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_leds.c`
- Purpose: integrates the NIC’s LED control register with the Linux LED subsystem and netdev trigger model.
- Important symbols/configuration: three LEDs are exposed (`IGC_NUM_LEDS`); `igc_led_select()` maps logical LED index to `IGC_LEDCTL` mask/shift/blink bits; `igc_led_set/get()` wrap PM + mutex-protected MMIO; `igc_led_hw_control_*` translates netdev trigger flags to hardware link/activity modes.
- Dependencies: Linux LED core (`struct led_classdev`), PM runtime, netdev trigger UAPI bits, PCI helpers, and driver MMIO access through `rd32/wr32`.
- Integration role: optional user-visible LED management layer for link/activity indication, registered per-netdevice by `igc_led_setup()` and cleaned up by `igc_led_free()`.
- Risks/study notes: `igc_setup_ldev()` assigns `led_cdev->name` to a stack buffer (`led_name`), leaving a dangling pointer after return; that is a serious lifetime bug. `igc_led_hw_control_get()` does not initialize `*flags` for ON/OFF or unknown modes. PM calls ignore `pm_runtime_get_sync()` error handling.
