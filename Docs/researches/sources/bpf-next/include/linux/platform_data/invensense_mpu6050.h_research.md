# Research: sources/bpf-next/include/linux/platform_data/invensense_mpu6050.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/invensense_mpu6050.h`
Purpose: deprecated platform-data path for MPU6050 mounting orientation. Key symbols: `struct inv_mpu6050_platform_data { __s8 orientation[9]; }` with strict 3x3 rotation-matrix constraints in comments. Integration role is legacy non-DT orientation correction. Risks/study: comments explicitly deprecate this in favor of device-tree mounting matrices; malformed matrices silently distort sensor axes.
