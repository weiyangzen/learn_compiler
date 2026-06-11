# Research: sources/bpf-next/drivers/input/keyboard/mpr121_touchkey.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/mpr121_touchkey.c`
- Purpose: capacitive touchkey driver for Freescale/NXP MPR121, supporting interrupt or polling mode.
- Important symbols/config: `mpr121_phys_init()` writes threshold/filter/autoconfig registers and enables `keycount | ELECTRODE_CONF_QUICK_CHARGE`; `mpr_touchkey_report()` reads 12-bit touch status, diffs against `statusbits`, and reports `MSC_SCAN` plus keys.
- Dependencies/integration: uses I2C SMBus, regulator-managed `vdd`, DT/property-provided `linux,keycodes`, optional `poll-interval`, and standard input registration.
- Risks/study notes: threshold init loop runs `i <= MPR121_MAX_KEY_COUNT`, i.e. 13 iterations, which is notable against the nominal 12-key device; resume writes only `keycount` back to `ELECTRODE_CONF_ADDR`, dropping the quick-charge bit set during initial configuration.
