# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_connector_test.c

Source group: `group-001812-a79828006737`
Grouped report: `Docs/researches/groups/group-001812-a79828006737_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_connector_test.c`
- Purpose: broad KUnit coverage for DRM connector core helpers: managed init (`drmm_connector_init` / `_hdmi_init`), dynamic connector init/register flows, property attachment, TV mode/name helpers, HDMI format/name helpers, and TMDS clock computation.
- Important symbols:
  - `struct drm_connector_init_priv` bundles a helper DRM device, one connector, and a dummy I2C DDC adapter.
  - `dummy_funcs`, `dummy_dynamic_init_funcs`, `dummy_hdmi_funcs` provide the minimum connector/HDMI callbacks needed to exercise init paths.
  - `drm_test_connector_init()` builds the test fixture and registers the fake adapter; many suites reuse it.
  - Parameterized matrices use `KUNIT_ARRAY_PARAM(...)` for connector types, HDMI YUV420 compatibility, TV mode names, and HDMI output/broadcast names.
- Dependencies/config:
  - Pulls in DRM atomic/state helpers, EDID/modes code, HDMI helper APIs, I2C core, and internal DRM CRTC headers.
  - Some assertions are configuration-sensitive, notably debugfs checks gated by `CONFIG_DEBUG_FS`.
- Integration role:
  - Acts as contract coverage for connector registration semantics: when connectors appear on `connector_list`, when sysfs/debugfs/mode objects are created, which default properties are attached, and how HDMI metadata/max-bpc rules are enforced.
  - The HDMI clock tests pin expected rate calculations for RGB/YUV420/YUV422 across VIC-specific exceptions.
- Risks/gaps:
  - Uses dummy I2C/infoframe handlers, so it does not validate real DDC/EDID transactions or actual infoframe payload encoding.
  - Mostly happy-path plus argument validation; little coverage for teardown races, repeated registration misuse, or deeper state/property mutation after init.
  - Some checks are tightly coupled to current internal list/registration-state behavior.
- Study notes:
  - Good map of connector lifecycle layering: `drmm_connector_init` vs `drm_connector_dynamic_init` vs `drm_connector_dynamic_register`.
  - The max-bpc tests show when HDR metadata is expected to be attached.
  - `drm_hdmi_compute_mode_clock()` expectations are explicit and useful for understanding TMDS-rate rules.
