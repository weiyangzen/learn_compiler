# Research: sources/bpf-next/drivers/gpu/drm/radeon/atombios_encoders.c

Source group: `group-001772-671602e3b18f`
Grouped report: `Docs/researches/groups/group-001772-671602e3b18f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_encoders.c`
- Purpose: AtomBIOS encoder management for DAC/TMDS/LVDS/DVO/UNIPHY/eDP/DP, including backlight control, encoder mode selection, DIG routing, external bridges, DPMS, and encoder object creation.
- Important symbols:
  - Backlight path: `atombios_get_backlight_level`, `atombios_set_backlight_level`, `radeon_atom_backlight_init/exit`.
  - Mode selection/fixup: `radeon_atom_mode_fixup`, `atombios_get_encoder_mode`.
  - Per-encoder table drivers: `atombios_dac_setup`, `atombios_tv_setup`, `atombios_dvo_setup`, `atombios_digital_setup`.
  - DIG control: `atombios_dig_encoder_setup2`, `atombios_dig_transmitter_setup2`, `atombios_set_edp_panel_power`, `atombios_external_encoder_setup`.
  - Lifecycle hooks: `radeon_atom_encoder_prepare`, `radeon_atom_encoder_mode_set`, `radeon_atom_encoder_commit`, `radeon_atom_encoder_disable`, plus helper tables.
  - Resource assignment: `radeon_atom_pick_dig_encoder`, `radeon_atom_release_dig_encoder`, `radeon_add_atom_encoder`.
- Dependencies/configuration: DRM encoder helpers, ACPI/video backlight policy, DMI/PCI quirks, Radeon audio hooks, DP helpers, AtomBIOS command tables, and many encoder-private structs (`radeon_encoder_atom_dig`, `radeon_encoder_atom_dac`).
- Integration role: this is the encoder-side control plane. It interprets connector type and policy into Atom encoder/transmitter commands, coordinates with CRTC setup, owns DIG encoder allocation, and wires up helper callbacks during device init.
- Risks:
  - Extensive union overlay plus table-version switching is fragile; config bytes are reused across revisions and easy to misread.
  - DIG encoder assignment depends on ASIC topology, DMI quirks, and link selection; mistakes cause dark panels or encoder conflicts.
  - eDP/DPMS/backlight ordering is delicate, especially around panel power and bridge quirks like `TRAVIS`.
  - `atombios_get_encoder_mode` assumes a connector can be found and is central to many downstream branches.
- Study notes: the architecture comments above `atombios_dig_encoder_setup2` and the logic in `radeon_atom_pick_dig_encoder` are the best entry points for understanding display routing on DCE3+ parts.
