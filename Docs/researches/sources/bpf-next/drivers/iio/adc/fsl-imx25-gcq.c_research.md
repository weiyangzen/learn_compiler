# Research: sources/bpf-next/drivers/iio/adc/fsl-imx25-gcq.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/fsl-imx25-gcq.c`
- Purpose: IIO driver for the i.MX25 Generic Conversion Queue block attached to the TSADC, exposing 8 voltage channels and per-channel scale.
- Key symbols/config: `mx25_gcq_priv` stores regmap, shared parent clock, IRQ completion, optional reference regulators, and cached per-channel reference voltage in mV; `mx25_gcq_setup_cfgs()` programs default queue configs and overrides them from child firmware nodes (`reg`, `fsl,adc-refp`, `fsl,adc-refn`).
- Integration/deps: relies on parent `mx25_tsadc` MFD data for the clock, regmap over MMIO, optional external vref regulators named `vref-yp/xp/ext`, and OF compatible `"fsl,imx25-gcq"`.
- Risks/study notes: conversion path rewrites queue item 0 and waits up to 2s on IRQ completion; external reference voltage is read once during probe and cached, so dynamic regulator changes are not reflected later; queue/IRQ control is serialized with a mutex to prevent register sequence corruption.
