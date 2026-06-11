# Research: sources/bpf-next/include/linux/platform_data/st_sensors_pdata.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/st_sensors_pdata.h`
Purpose: common platform-data for ST sensors. Key symbols: `struct st_sensors_platform_data { drdy_int_pin, open_drain, spi_3wire, pullups, wakeup_source }`. Integration role is selecting interrupt pin routing and bus electrical mode. Risks/study: applicability varies by sensor family, called out in comments.
