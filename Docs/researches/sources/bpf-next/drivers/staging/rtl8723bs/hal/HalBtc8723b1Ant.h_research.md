# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b1Ant.h

Source group: `group-003345-23e865ec4fcd`
Grouped report: `Docs/researches/groups/group-003345-23e865ec4fcd_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b1Ant.h`
- Purpose: public definitions for the 8723B 1-antenna coexistence module: BT info bitfields, Wi-Fi/BT/coexistence-state enums, persistent DM/STA structs, and exported notification APIs.
- Important symbols: BT info bits like `BT_INFO_8723B_1ANT_B_A2DP`/`_HID`/`_ACL_BUSY`, status enums `BT_8723B_1ANT_BT_STATUS_*`, `BT_8723B_1ANT_WIFI_STATUS_*`, algorithm enums `BT_8723B_1ANT_COEX_ALGO_*`, and state structs `coex_dm_8723b_1ant` / `coex_sta_8723b_1ant`.
- Dependencies/config: relies on common driver macros like `BIT()`, `bool`, and the external `btc_coexist` interface. The struct fields map directly to the `.c` file’s policy state and cached hardware settings.
- Integration role: contract between the coexistence engine and the rest of the driver. The exported `EXhalbtc8723b1ant_*` functions are the notification surface used by scan/connect/media/power paths.
- Risks: the visible header has no include guard, so safe inclusion depends on external include discipline. Enum values and struct fields are tightly coupled to switch statements and magic-type tables in the implementation, so accidental renumbering would break policy behavior.
- Study notes: this header is the best starting map for the coexistence state machine; the `coex_dm_*` struct tracks programmed outputs, while `coex_sta_*` tracks observed inputs and counters.
