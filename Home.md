### context

Alan and I are contributing on code. We agreed to to things on github, the workflow is under adjustments, thus these preliminary notes page.

### guidelines

create the issues in the main repo (e.g. Alan's).
Create branch in a forked repo, and create the PR to the main repo.
If the issues are created in the forked repo (as I did by mistake),
we cannot reference the issue in the PR.

### notes

probably spurious __inity__.py in the root of the repo. https://github.com/alanvalejo/bnoc/pull/1 should be approved by Alan or reacted upon with a reason to maintain the file.

the input file names in the readme don't match the existing files in the `input/` folder. Probably left over from previous versions. Corrected them in the PR.

`view.py` is probably `pynetviewer.py` from the repo with same name (also corrected in the PR). Such file is not pushed with executable mode, which can be another dummy PR for this other repo.

### todo

understand how to add bnoc as a dependency to binetvis.
Options:
* use git-related tools.
* Create a Makefile target to correctly clone the repo in the version used.
* Pig-mode: add the needed files from bnoc repo to the ml-net-gui repo. bnoc repo has ~250kB if removed `.git` and `img/`.
* Best, chosen for now, release it on PyPI: https://github.com/ttm/bnoc/issues/2 . Started with https://github.com/alanvalejo/bnoc/pull/2