# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/metadata.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/metadata.py`
- Purpose: parse and validate Python core metadata (`METADATA`/`PKG-INFO`) into structured and validated objects.
- Important symbols: `RawMetadata` typed dict; `parse_email()`; `Metadata` with descriptor-based `_Validator` fields; `InvalidMetadata`; backported `ExceptionGroup`; mapping tables between email header names and normalized keys.
- Dependencies: stdlib `email.*`, local `requirements`, `specifiers`, `utils`, `version`.
- Integration role: higher-level metadata consumers can parse raw RFC822-style metadata and get typed `Version`, `Requirement`, `SpecifierSet`, validated extras, etc.
- Risks: very permissive parse phase followed by validation phase; invalid/unparsed fields accumulate into `ExceptionGroup`; descriptor caching mutates `_raw` as fields are accessed.
- Study notes: the main split is `parse_email()` for lossy-but-structured extraction, then `Metadata.from_raw(..., validate=True)` for semantic enforcement.
