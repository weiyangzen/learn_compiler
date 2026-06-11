# Research: sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_reg.h

Source group: `group-002135-db80e830fa53`
Grouped report: `Docs/researches/groups/group-002135-db80e830fa53_research.md`

## `sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_reg.h`
- Purpose: shared ABI header for ET8EK8 register programming and mode metadata.
- Key symbols/config: `struct et8ek8_mode` carries sensor windowing, output dimensions, pixel clock, frame interval, exposure cap, bus format, and sensitivity; `struct et8ek8_reg` models typed register operations; `struct et8ek8_reglist` and `struct et8ek8_meta_reglist` define the table format used by `et8ek8_mode.c`.
- Dependencies/integration: pulls in Linux I2C/V4L2 core types and forward-declares V4L2 pad-format helpers; `extern struct et8ek8_meta_reglist meta_reglist;` is the bridge between static tables and the runtime driver.
- Risks: flexible-array members plus sentinel termination mean callers must stop on `ET8EK8_REG_TERM` / `NULL` correctly; the `type` field is open-coded integers, so misuse is easy if producer and consumer diverge.
- Study notes: the important contract is not register addresses but list semantics: `ET8EK8_REGLIST_POWERON`, `ET8EK8_REGLIST_MODE`, and feature toggles like `LSC`/`ANR` encode how a driver should classify and apply each list.
