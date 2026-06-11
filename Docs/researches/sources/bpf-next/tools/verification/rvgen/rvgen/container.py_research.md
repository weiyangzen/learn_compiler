# Research: sources/bpf-next/tools/verification/rvgen/rvgen/container.py

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/container.py`
**Purpose:** generator subclass for RV monitor containers rather than individual monitors. **Important symbols:** `Container`, `template_dir = "container"`, `fill_model_h()`, overridden `fill_kconfig_tooltip()`. **Dependencies/integration:** extends `generator.RVGenerator` and reuses template/auto-patch machinery. **Risks/study notes:** mostly a light specialization; auto-patching still uses naive marker replacement from the base class.
