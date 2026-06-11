# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/Makefile

Source group: `group-002798-d7c2f74acf5e`
Grouped report: `Docs/researches/groups/group-002798-d7c2f74acf5e_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/Makefile`
Purpose: build manifest for iwlegacy common code and the 3945/4965 device modules.

Important symbols/configuration:
- Base shared object: `obj-$(CONFIG_IWLEGACY) += iwlegacy.o`, with `common.o` always included and `debug.o` added under `CONFIG_IWLEGACY_DEBUGFS`.
- 4965 module: `obj-$(CONFIG_IWL4965) += iwl4965.o` built from `4965.o 4965-mac.o 4965-rs.o 4965-calib.o`, plus `4965-debug.o` when debugfs is enabled.
- 3945 module similarly assembled from its device-specific sources.

Dependencies:
- Directly driven by the Kconfig symbols in `Kconfig`.
- Assumes per-device objects are linked on top of the shared `iwlegacy.o` support layer.

Integration role:
- Shows the source-file partitioning for the 4965 driver: core device logic (`4965.o`), mac80211 glue (`4965-mac.o`), rate scaling (`4965-rs.o`), calibration (`4965-calib.o`), optional debugfs (`4965-debug.o`).

Risks:
- Conditional object inclusion means debugfs-visible code paths are split across build flags; missing symbols or feature assumptions can surface only in some configs.
- `iwlegacy-objs += $(iwlegacy-m)` suggests more common objects may be injected from outside this snippet; analysis should not assume the full link set from this file alone.

Study notes:
- This is the quickest source-level map of the 4965 driver’s compilation units.
- For the provided subset, it confirms `4965-rs.c` is a standalone compilation unit rather than inline support inside `4965.o`.
