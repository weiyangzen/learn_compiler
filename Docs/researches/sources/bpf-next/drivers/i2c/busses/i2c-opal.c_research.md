# Research: sources/bpf-next/drivers/i2c/busses/i2c-opal.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-opal.c`
- Purpose: firmware-backed I2C adapter that translates Linux I2C/SMBus requests into asynchronous OPAL firmware calls instead of touching hardware directly.
- Key symbols/config: `i2c_opal_send_request()`, `i2c_opal_xfer()`, `i2c_opal_smbus_xfer()`, and `i2c_opal_translate_error()`; requests are expressed through `struct opal_i2c_request` using physical buffer addresses.
- Dependencies/integration/risk: depends on OPAL async token/message APIs, OF `ibm,opal-id`, and firmware presence (`FW_FEATURE_OPAL`). Risk areas are the narrow supported combined-message model, use of `__pa()` on buffers, and tight coupling to firmware return semantics rather than controller-visible bus state.
