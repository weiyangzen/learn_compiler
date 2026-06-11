# Research: sources/bpf-next/drivers/iio/chemical/ens160_i2c.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/ens160_i2c.c`
Thin I2C wrapper around the ENS160 core. It creates an 8-bit regmap and forwards `client->irq` and name `"ens160"` into `devm_ens160_core_probe()`. Integration role is pure transport glue.
