# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_common.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_common.c`
Contains one utility: `cxd2880_convert2s_complement`. It sign-extends an unsigned register field of arbitrary bit length into a host `int`, treating `bitlen == 0` or `>= 32` as passthrough. This helper is reused by monitor/tuning code for carrier offset, sampling offset, and RF level conversion. Risk is low but important: many measurement paths assume this conversion is correct, so mistakes here would corrupt derived metrics across the driver.
