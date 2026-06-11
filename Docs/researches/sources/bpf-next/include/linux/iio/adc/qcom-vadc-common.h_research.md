# Research: sources/bpf-next/include/linux/iio/adc/qcom-vadc-common.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/adc/qcom-vadc-common.h`
- Purpose: common calibration/scaling constants and APIs for Qualcomm PMIC ADC families.
- Important symbols: conversion timing/range constants, decimation and settling defaults, `enum vadc_calibration`, `struct vadc_linear_graph`, `enum vadc_scale_fn_type`, `struct adc5_data`, and helpers such as `qcom_vadc_scale()`, `qcom_adc5_hw_scale()`, and DT-to-enum conversion functions.
- Dependencies/integration: pure math/type header for Qualcomm ADC drivers; drivers feed raw codes plus prescale/calibration metadata into these routines.
- Risks: multiple scale-function variants exist for subtly different hardware-calibrated and thermistor modes; choosing the wrong `vadc_scale_fn_type` will silently mis-scale values.
- Study notes: this is the numeric conversion layer underneath the Gen3 common header.
