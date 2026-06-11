# Research: sources/babeltrace/src/bindings/python/bt2/bt2/field_class.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/field_class.py`
Purpose: schema/model layer for all field classes, including user attributes, structure members, enumeration mappings, selector-linked options/variants, arrays, and blobs. Important symbols: factory helpers `_create_field_class_from_ptr*()`, `IntegerDisplayBase`, `_FieldClassConst/_FieldClass`, specialized field-class families, member/option wrapper objects, and `_FIELD_CLASS_TYPE_TO_CONST_OBJ/_FIELD_CLASS_TYPE_TO_OBJ`. Dependencies/integration: uses `native_bt` almost exclusively for schema inspection/mutation, plus `field_path`, `field_location`, `integer_range_set`, `value`, and `user_attributes` mixins. Risks/study notes: MIP-version branching is pervasive for selector/length references (`field_path` in MIP 0 vs `field_location` in MIP >=1); many append/add APIs validate duplicates and empty ranges in Python, but one visible TODO notes variant option range overlap checks are not implemented here.
