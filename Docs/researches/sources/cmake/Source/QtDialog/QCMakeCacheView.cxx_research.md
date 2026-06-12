# Research: sources/cmake/Source/QtDialog/QCMakeCacheView.cxx

## Purpose
Implements the cache view, cache model, proxy filters, and delegate that let `cmake-gui` browse and edit `CMakeCache.txt` entries.

## Important APIs/Data Structures
- `QCMakeSearchFilter` matches search text against cache keys and values.
- `QCMakeAdvancedFilter` hides advanced entries unless enabled.
- `QCMakeCacheModel` stores `QCMakeProperty` rows, groups them optionally by prefix, tracks “new” properties, and controls editability.
- `QCMakeCacheModelDelegate` creates type-aware editors, tracks user changes, and handles boolean toggles.

## Control Flow
`QCMakeCacheView` chains the advanced filter under the search filter over the real model, then installs the custom delegate. `QCMakeCacheModel::setProperties()` computes which entries are new versus preexisting, repopulates the model in flat or grouped form, and highlights new rows. The delegate selects path/filepath editors, combo boxes for `STRINGS` properties, or plain line edits, and records every user mutation back into a `QSet<QCMakeProperty>`. Search and advanced filtering operate entirely through proxy models, so the view can preserve one source model while changing visibility rules.

## Dependencies
- Uses Qt view/model/delegate APIs plus `QCMake.h`, `QCMakeWidgets.h`, and `QCMakeSizeType.h`.

## Integration Points
Embedded in `CMakeSetupDialog` as the main cache editor. It consumes `QCMake::propertiesChanged` and feeds edited properties back through `QCMake::setProperties`.

## Risks
The model rebuild logic is nontrivial and depends on set-based comparisons, proxy-model mapping, and grouping rules; regressions here can silently drop edits or misclassify new entries. The delegate also carries a historical focus workaround around file dialogs, which indicates prior stability issues.

## Test/Build Signals
Built into `CMakeGUILib`. Good signals include search filtering, advanced filtering, grouped/flat switching, bool toggling, path/file editors, change tracking, and preservation of property values through resets.
