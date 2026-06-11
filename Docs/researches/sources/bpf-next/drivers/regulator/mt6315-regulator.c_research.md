# Research: sources/bpf-next/drivers/regulator/mt6315-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6315-regulator.c`
- Purpose: SPMI regulator driver for MediaTek MT6315 buck regulators, with four programmable bucks, per-platform PWM-mode masks, and an explicit shutdown power-off sequence.
- Important symbols/config: `struct mt6315_regulator_info` augments `regulator_desc` with status and low-power mode metadata; `MT_BUCK` builds each buck descriptor; `mt6315_regulator_get_mode()` and `_set_mode()` use `modeset_mask[]` prepared from the SPMI slave ID (`usid`) to handle shared/4-phase PWM control registers.
- Dependencies/integration: uses regmap-over-SPMI, standard regulator framework linear-range helpers, OF mode mapping, and a driver-private `mt_regulator_init_data` passed as `driver_data` to all regulators.
- Risks/study notes: the mode logic is the interesting part. For `REGULATOR_MODE_NORMAL`, the implementation returns `-EINVAL` if the current mode is already normal rather than treating it as a no-op. Shutdown writes a protection key sequence before enabling PMIC power-off behavior.
