# Research: sources/bpf-next/drivers/misc/amd-sbi/rmi-i2c.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/amd-sbi/rmi-i2c.c`
Purpose: bus probe/remove code for AMD SB-RMI over both I2C and I3C, including revision-based regmap selection and common device setup.
Important symbols: `sbrmi_common_probe()` allocates `struct sbrmi_data`, enables alerts, caches max power limit, and registers hwmon + miscdevice; `sbrmi_i2c_probe()` / `sbrmi_i3c_probe()` select 8-bit vs 16-bit register-address regmaps based on revision.
Dependencies: I2C, I3C, regmap, OF matching, and the shared protocol core.
Integration role: entrypoint that binds hardware transport to the protocol/ioctl core and optional hwmon interface.
Risks: initial revision read always uses the 8-bit regmap and assumes that is safe enough; I2C remove nulls miscdevice fields after deregistration but I3C remove does not, though deregistration is still performed.
Study notes: I3C probing additionally filters on instance ID `1` to exclude other AMD OOB devices with the same PID family.
