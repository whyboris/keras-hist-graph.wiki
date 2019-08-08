### Reminder for [how to release](https://packaging.python.org/tutorials/packaging-projects/):

Make sure to `pip install --upgrade`
- setuptools 
- wheel
- twine

Update `version=` in `setup.py`

Build with:
```
py setup.py sdist bdist_wheel
```

Remove the old versions from `/dist` folder

Upload with:
```sh
py -m twine upload --repository-url https://upload.pypi.org/legacy/ dist/*
```

Create a [new release](https://github.com/whyboris/keras-hist-graph/releases)

🚀 