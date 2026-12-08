# Retail-sales-data-analysis
Exploratory Data Analysis of retail sales data using Python, Pandas, NumPy, Matplotlib and Seaborn.
# Retail Sales Data Analysis

## Project Overview
This beginner-level Data Science project analyses retail sales data using Python. The objective is to understand sales performance, profitability, customer behaviour and product performance.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Activities
- Data loading and exploration
- Missing value and duplicate checking
- Statistical analysis
- Sales and profit calculations
- Category-wise and region-wise analysis
- Product performance analysis
- Monthly sales trends
- Data visualisation

## Key Metrics
- Total Sales: 2,297,200.86
- Total Profit: 286,397.02

## Key Learnings
- Working with real-world retail data
- Data cleaning and preprocessing
- Grouping and aggregating data using Pandas
- Creating visualisations
- Extracting business insights

## Conclusion{
  "nbformat": 4,
  "nbformat_minor": 0,
  "metadata": {
    "colab": {
      "provenance": []
    },
    "kernelspec": {
      "name": "python3",
      "display_name": "Python 3"
    },
    "language_info": {
      "name": "python"
    }
  },
  "cells": [
    {
      "cell_type": "code",
      "execution_count": 2,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 73
        },
        "id": "is0FMDM5I5UI",
        "outputId": "80d3911e-9cc8-4ea0-c244-196561ff9aba"
      },
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<IPython.core.display.HTML object>"
            ],
            "text/html": [
              "\n",
              "     <input type=\"file\" id=\"files-61d1920e-6d3f-47c0-905d-831761c424b9\" name=\"files[]\" multiple disabled\n",
              "        style=\"border:none\" />\n",
              "     <output id=\"result-61d1920e-6d3f-47c0-905d-831761c424b9\">\n",
              "      Upload widget is only available when the cell has been executed in the\n",
              "      current browser session. Please rerun this cell to enable.\n",
              "      </output>\n",
              "      <script>// Copyright 2017 Google LLC\n",
              "//\n",
              "// Licensed under the Apache License, Version 2.0 (the \"License\");\n",
              "// you may not use this file except in compliance with the License.\n",
              "// You may obtain a copy of the License at\n",
              "//\n",
              "//      http://www.apache.org/licenses/LICENSE-2.0\n",
              "//\n",
              "// Unless required by applicable law or agreed to in writing, software\n",
              "// distributed under the License is distributed on an \"AS IS\" BASIS,\n",
              "// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n",
              "// See the License for the specific language governing permissions and\n",
              "// limitations under the License.\n",
              "\n",
              "/**\n",
              " * @fileoverview Helpers for google.colab Python module.\n",
              " */\n",
              "(function(scope) {\n",
              "function span(text, styleAttributes = {}) {\n",
              "  const element = document.createElement('span');\n",
              "  element.textContent = text;\n",
              "  for (const key of Object.keys(styleAttributes)) {\n",
              "    element.style[key] = styleAttributes[key];\n",
              "  }\n",
              "  return element;\n",
              "}\n",
              "\n",
              "// Max number of bytes which will be uploaded at a time.\n",
              "const MAX_PAYLOAD_SIZE = 100 * 1024;\n",
              "\n",
              "function _uploadFiles(inputId, outputId) {\n",
              "  const steps = uploadFilesStep(inputId, outputId);\n",
              "  const outputElement = document.getElementById(outputId);\n",
              "  // Cache steps on the outputElement to make it available for the next call\n",
              "  // to uploadFilesContinue from Python.\n",
              "  outputElement.steps = steps;\n",
              "\n",
              "  return _uploadFilesContinue(outputId);\n",
              "}\n",
              "\n",
              "// This is roughly an async generator (not supported in the browser yet),\n",
              "// where there are multiple asynchronous steps and the Python side is going\n",
              "// to poll for completion of each step.\n",
              "// This uses a Promise to block the python side on completion of each step,\n",
              "// then passes the result of the previous step as the input to the next step.\n",
              "function _uploadFilesContinue(outputId) {\n",
              "  const outputElement = document.getElementById(outputId);\n",
              "  const steps = outputElement.steps;\n",
              "\n",
              "  const next = steps.next(outputElement.lastPromiseValue);\n",
              "  return Promise.resolve(next.value.promise).then((value) => {\n",
              "    // Cache the last promise value to make it available to the next\n",
              "    // step of the generator.\n",
              "    outputElement.lastPromiseValue = value;\n",
              "    return next.value.response;\n",
              "  });\n",
              "}\n",
              "\n",
              "/**\n",
              " * Generator function which is called between each async step of the upload\n",
              " * process.\n",
              " * @param {string} inputId Element ID of the input file picker element.\n",
              " * @param {string} outputId Element ID of the output display.\n",
              " * @return {!Iterable<!Object>} Iterable of next steps.\n",
              " */\n",
              "function* uploadFilesStep(inputId, outputId) {\n",
              "  const inputElement = document.getElementById(inputId);\n",
              "  inputElement.disabled = false;\n",
              "\n",
              "  const outputElement = document.getElementById(outputId);\n",
              "  outputElement.innerHTML = '';\n",
              "\n",
              "  const pickedPromise = new Promise((resolve) => {\n",
              "    inputElement.addEventListener('change', (e) => {\n",
              "      resolve(e.target.files);\n",
              "    });\n",
              "  });\n",
              "\n",
              "  const cancel = document.createElement('button');\n",
              "  inputElement.parentElement.appendChild(cancel);\n",
              "  cancel.textContent = 'Cancel upload';\n",
              "  const cancelPromise = new Promise((resolve) => {\n",
              "    cancel.onclick = () => {\n",
              "      resolve(null);\n",
              "    };\n",
              "  });\n",
              "\n",
              "  // Wait for the user to pick the files.\n",
              "  const files = yield {\n",
              "    promise: Promise.race([pickedPromise, cancelPromise]),\n",
              "    response: {\n",
              "      action: 'starting',\n",
              "    }\n",
              "  };\n",
              "\n",
              "  cancel.remove();\n",
              "\n",
              "  // Disable the input element since further picks are not allowed.\n",
              "  inputElement.disabled = true;\n",
              "\n",
              "  if (!files) {\n",
              "    return {\n",
              "      response: {\n",
              "        action: 'complete',\n",
              "      }\n",
              "    };\n",
              "  }\n",
              "\n",
              "  for (const file of files) {\n",
              "    const li = document.createElement('li');\n",
              "    li.append(span(file.name, {fontWeight: 'bold'}));\n",
              "    li.append(span(\n",
              "        `(${file.type || 'n/a'}) - ${file.size} bytes, ` +\n",
              "        `last modified: ${\n",
              "            file.lastModifiedDate ? file.lastModifiedDate.toLocaleDateString() :\n",
              "                                    'n/a'} - `));\n",
              "    const percent = span('0% done');\n",
              "    li.appendChild(percent);\n",
              "\n",
              "    outputElement.appendChild(li);\n",
              "\n",
              "    const fileDataPromise = new Promise((resolve) => {\n",
              "      const reader = new FileReader();\n",
              "      reader.onload = (e) => {\n",
              "        resolve(e.target.result);\n",
              "      };\n",
              "      reader.readAsArrayBuffer(file);\n",
              "    });\n",
              "    // Wait for the data to be ready.\n",
              "    let fileData = yield {\n",
              "      promise: fileDataPromise,\n",
              "      response: {\n",
              "        action: 'continue',\n",
              "      }\n",
              "    };\n",
              "\n",
              "    // Use a chunked sending to avoid message size limits. See b/62115660.\n",
              "    let position = 0;\n",
              "    do {\n",
              "      const length = Math.min(fileData.byteLength - position, MAX_PAYLOAD_SIZE);\n",
              "      const chunk = new Uint8Array(fileData, position, length);\n",
              "      position += length;\n",
              "\n",
              "      const base64 = btoa(String.fromCharCode.apply(null, chunk));\n",
              "      yield {\n",
              "        response: {\n",
              "          action: 'append',\n",
              "          file: file.name,\n",
              "          data: base64,\n",
              "        },\n",
              "      };\n",
              "\n",
              "      let percentDone = fileData.byteLength === 0 ?\n",
              "          100 :\n",
              "          Math.round((position / fileData.byteLength) * 100);\n",
              "      percent.textContent = `${percentDone}% done`;\n",
              "\n",
              "    } while (position < fileData.byteLength);\n",
              "  }\n",
              "\n",
              "  // All done.\n",
              "  yield {\n",
              "    response: {\n",
              "      action: 'complete',\n",
              "    }\n",
              "  };\n",
              "}\n",
              "\n",
              "scope.google = scope.google || {};\n",
              "scope.google.colab = scope.google.colab || {};\n",
              "scope.google.colab._files = {\n",
              "  _uploadFiles,\n",
              "  _uploadFilesContinue,\n",
              "};\n",
              "})(self);\n",
              "</script> "
            ]
          },
          "metadata": {}
        },
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Saving Sample - Superstore.csv to Sample - Superstore (1).csv\n"
          ]
        }
      ],
      "source": [
        "import pandas as pd\n",
        "import numpy as np\n",
        "import matplotlib.pyplot as plt\n",
        "import seaborn as sns\n",
        "\n",
        "from google.colab import files\n",
        "uploaded = files.upload()\n"
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "df = pd.read_csv(\"Sample - Superstore.csv\", encoding=\"latin1\")\n",
        "\n",
        "df.head()"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 585
        },
        "id": "1F8f-Iab4Qqz",
        "outputId": "751571f5-ff64-4b66-b3cf-a211b0a1873b"
      },
      "execution_count": 7,
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "   Row ID        Order ID  Order Date   Ship Date       Ship Mode Customer ID  \\\n",
              "0       1  CA-2016-152156   11/8/2016  11/11/2016    Second Class    CG-12520   \n",
              "1       2  CA-2016-152156   11/8/2016  11/11/2016    Second Class    CG-12520   \n",
              "2       3  CA-2016-138688   6/12/2016   6/16/2016    Second Class    DV-13045   \n",
              "3       4  US-2015-108966  10/11/2015  10/18/2015  Standard Class    SO-20335   \n",
              "4       5  US-2015-108966  10/11/2015  10/18/2015  Standard Class    SO-20335   \n",
              "\n",
              "     Customer Name    Segment        Country             City  ...  \\\n",
              "0      Claire Gute   Consumer  United States        Henderson  ...   \n",
              "1      Claire Gute   Consumer  United States        Henderson  ...   \n",
              "2  Darrin Van Huff  Corporate  United States      Los Angeles  ...   \n",
              "3   Sean O'Donnell   Consumer  United States  Fort Lauderdale  ...   \n",
              "4   Sean O'Donnell   Consumer  United States  Fort Lauderdale  ...   \n",
              "\n",
              "  Postal Code  Region       Product ID         Category Sub-Category  \\\n",
              "0       42420   South  FUR-BO-10001798        Furniture    Bookcases   \n",
              "1       42420   South  FUR-CH-10000454        Furniture       Chairs   \n",
              "2       90036    West  OFF-LA-10000240  Office Supplies       Labels   \n",
              "3       33311   South  FUR-TA-10000577        Furniture       Tables   \n",
              "4       33311   South  OFF-ST-10000760  Office Supplies      Storage   \n",
              "\n",
              "                                        Product Name     Sales  Quantity  \\\n",
              "0                  Bush Somerset Collection Bookcase  261.9600         2   \n",
              "1  Hon Deluxe Fabric Upholstered Stacking Chairs,...  731.9400         3   \n",
              "2  Self-Adhesive Address Labels for Typewriters b...   14.6200         2   \n",
              "3      Bretford CR4500 Series Slim Rectangular Table  957.5775         5   \n",
              "4                     Eldon Fold 'N Roll Cart System   22.3680         2   \n",
              "\n",
              "   Discount    Profit  \n",
              "0      0.00   41.9136  \n",
              "1      0.00  219.5820  \n",
              "2      0.00    6.8714  \n",
              "3      0.45 -383.0310  \n",
              "4      0.20    2.5164  \n",
              "\n",
              "[5 rows x 21 columns]"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-3988a574-c72c-4cd2-91be-64a1c6e8c080\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>Row ID</th>\n",
              "      <th>Order ID</th>\n",
              "      <th>Order Date</th>\n",
              "      <th>Ship Date</th>\n",
              "      <th>Ship Mode</th>\n",
              "      <th>Customer ID</th>\n",
              "      <th>Customer Name</th>\n",
              "      <th>Segment</th>\n",
              "      <th>Country</th>\n",
              "      <th>City</th>\n",
              "      <th>...</th>\n",
              "      <th>Postal Code</th>\n",
              "      <th>Region</th>\n",
              "      <th>Product ID</th>\n",
              "      <th>Category</th>\n",
              "      <th>Sub-Category</th>\n",
              "      <th>Product Name</th>\n",
              "      <th>Sales</th>\n",
              "      <th>Quantity</th>\n",
              "      <th>Discount</th>\n",
              "      <th>Profit</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>0</th>\n",
              "      <td>1</td>\n",
              "      <td>CA-2016-152156</td>\n",
              "      <td>11/8/2016</td>\n",
              "      <td>11/11/2016</td>\n",
              "      <td>Second Class</td>\n",
              "      <td>CG-12520</td>\n",
              "      <td>Claire Gute</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Henderson</td>\n",
              "      <td>...</td>\n",
              "      <td>42420</td>\n",
              "      <td>South</td>\n",
              "      <td>FUR-BO-10001798</td>\n",
              "      <td>Furniture</td>\n",
              "      <td>Bookcases</td>\n",
              "      <td>Bush Somerset Collection Bookcase</td>\n",
              "      <td>261.9600</td>\n",
              "      <td>2</td>\n",
              "      <td>0.00</td>\n",
              "      <td>41.9136</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>1</th>\n",
              "      <td>2</td>\n",
              "      <td>CA-2016-152156</td>\n",
              "      <td>11/8/2016</td>\n",
              "      <td>11/11/2016</td>\n",
              "      <td>Second Class</td>\n",
              "      <td>CG-12520</td>\n",
              "      <td>Claire Gute</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Henderson</td>\n",
              "      <td>...</td>\n",
              "      <td>42420</td>\n",
              "      <td>South</td>\n",
              "      <td>FUR-CH-10000454</td>\n",
              "      <td>Furniture</td>\n",
              "      <td>Chairs</td>\n",
              "      <td>Hon Deluxe Fabric Upholstered Stacking Chairs,...</td>\n",
              "      <td>731.9400</td>\n",
              "      <td>3</td>\n",
              "      <td>0.00</td>\n",
              "      <td>219.5820</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>2</th>\n",
              "      <td>3</td>\n",
              "      <td>CA-2016-138688</td>\n",
              "      <td>6/12/2016</td>\n",
              "      <td>6/16/2016</td>\n",
              "      <td>Second Class</td>\n",
              "      <td>DV-13045</td>\n",
              "      <td>Darrin Van Huff</td>\n",
              "      <td>Corporate</td>\n",
              "      <td>United States</td>\n",
              "      <td>Los Angeles</td>\n",
              "      <td>...</td>\n",
              "      <td>90036</td>\n",
              "      <td>West</td>\n",
              "      <td>OFF-LA-10000240</td>\n",
              "      <td>Office Supplies</td>\n",
              "      <td>Labels</td>\n",
              "      <td>Self-Adhesive Address Labels for Typewriters b...</td>\n",
              "      <td>14.6200</td>\n",
              "      <td>2</td>\n",
              "      <td>0.00</td>\n",
              "      <td>6.8714</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>3</th>\n",
              "      <td>4</td>\n",
              "      <td>US-2015-108966</td>\n",
              "      <td>10/11/2015</td>\n",
              "      <td>10/18/2015</td>\n",
              "      <td>Standard Class</td>\n",
              "      <td>SO-20335</td>\n",
              "      <td>Sean O'Donnell</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Fort Lauderdale</td>\n",
              "      <td>...</td>\n",
              "      <td>33311</td>\n",
              "      <td>South</td>\n",
              "      <td>FUR-TA-10000577</td>\n",
              "      <td>Furniture</td>\n",
              "      <td>Tables</td>\n",
              "      <td>Bretford CR4500 Series Slim Rectangular Table</td>\n",
              "      <td>957.5775</td>\n",
              "      <td>5</td>\n",
              "      <td>0.45</td>\n",
              "      <td>-383.0310</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>4</th>\n",
              "      <td>5</td>\n",
              "      <td>US-2015-108966</td>\n",
              "      <td>10/11/2015</td>\n",
              "      <td>10/18/2015</td>\n",
              "      <td>Standard Class</td>\n",
              "      <td>SO-20335</td>\n",
              "      <td>Sean O'Donnell</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Fort Lauderdale</td>\n",
              "      <td>...</td>\n",
              "      <td>33311</td>\n",
              "      <td>South</td>\n",
              "      <td>OFF-ST-10000760</td>\n",
              "      <td>Office Supplies</td>\n",
              "      <td>Storage</td>\n",
              "      <td>Eldon Fold 'N Roll Cart System</td>\n",
              "      <td>22.3680</td>\n",
              "      <td>2</td>\n",
              "      <td>0.20</td>\n",
              "      <td>2.5164</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "<p>5 rows × 21 columns</p>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-3988a574-c72c-4cd2-91be-64a1c6e8c080')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-3988a574-c72c-4cd2-91be-64a1c6e8c080 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-3988a574-c72c-4cd2-91be-64a1c6e8c080');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "variable_name": "df"
            }
          },
          "metadata": {},
          "execution_count": 7
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "print(df.shape)\n",
        "\n",
        "print(df.columns)\n",
        "\n",
        "df.info()\n",
        "\n",
        "df.head()"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 1000
        },
        "id": "f2Gq03J0Xv1g",
        "outputId": "0b2156b6-60dc-40a7-ab03-924368f77ec6"
      },
      "execution_count": 8,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "(9994, 21)\n",
            "Index(['Row ID', 'Order ID', 'Order Date', 'Ship Date', 'Ship Mode',\n",
            "       'Customer ID', 'Customer Name', 'Segment', 'Country', 'City', 'State',\n",
            "       'Postal Code', 'Region', 'Product ID', 'Category', 'Sub-Category',\n",
            "       'Product Name', 'Sales', 'Quantity', 'Discount', 'Profit'],\n",
            "      dtype='object')\n",
            "<class 'pandas.core.frame.DataFrame'>\n",
            "RangeIndex: 9994 entries, 0 to 9993\n",
            "Data columns (total 21 columns):\n",
            " #   Column         Non-Null Count  Dtype  \n",
            "---  ------         --------------  -----  \n",
            " 0   Row ID         9994 non-null   int64  \n",
            " 1   Order ID       9994 non-null   object \n",
            " 2   Order Date     9994 non-null   object \n",
            " 3   Ship Date      9994 non-null   object \n",
            " 4   Ship Mode      9994 non-null   object \n",
            " 5   Customer ID    9994 non-null   object \n",
            " 6   Customer Name  9994 non-null   object \n",
            " 7   Segment        9994 non-null   object \n",
            " 8   Country        9994 non-null   object \n",
            " 9   City           9994 non-null   object \n",
            " 10  State          9994 non-null   object \n",
            " 11  Postal Code    9994 non-null   int64  \n",
            " 12  Region         9994 non-null   object \n",
            " 13  Product ID     9994 non-null   object \n",
            " 14  Category       9994 non-null   object \n",
            " 15  Sub-Category   9994 non-null   object \n",
            " 16  Product Name   9994 non-null   object \n",
            " 17  Sales          9994 non-null   float64\n",
            " 18  Quantity       9994 non-null   int64  \n",
            " 19  Discount       9994 non-null   float64\n",
            " 20  Profit         9994 non-null   float64\n",
            "dtypes: float64(3), int64(3), object(15)\n",
            "memory usage: 1.6+ MB\n"
          ]
        },
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "   Row ID        Order ID  Order Date   Ship Date       Ship Mode Customer ID  \\\n",
              "0       1  CA-2016-152156   11/8/2016  11/11/2016    Second Class    CG-12520   \n",
              "1       2  CA-2016-152156   11/8/2016  11/11/2016    Second Class    CG-12520   \n",
              "2       3  CA-2016-138688   6/12/2016   6/16/2016    Second Class    DV-13045   \n",
              "3       4  US-2015-108966  10/11/2015  10/18/2015  Standard Class    SO-20335   \n",
              "4       5  US-2015-108966  10/11/2015  10/18/2015  Standard Class    SO-20335   \n",
              "\n",
              "     Customer Name    Segment        Country             City  ...  \\\n",
              "0      Claire Gute   Consumer  United States        Henderson  ...   \n",
              "1      Claire Gute   Consumer  United States        Henderson  ...   \n",
              "2  Darrin Van Huff  Corporate  United States      Los Angeles  ...   \n",
              "3   Sean O'Donnell   Consumer  United States  Fort Lauderdale  ...   \n",
              "4   Sean O'Donnell   Consumer  United States  Fort Lauderdale  ...   \n",
              "\n",
              "  Postal Code  Region       Product ID         Category Sub-Category  \\\n",
              "0       42420   South  FUR-BO-10001798        Furniture    Bookcases   \n",
              "1       42420   South  FUR-CH-10000454        Furniture       Chairs   \n",
              "2       90036    West  OFF-LA-10000240  Office Supplies       Labels   \n",
              "3       33311   South  FUR-TA-10000577        Furniture       Tables   \n",
              "4       33311   South  OFF-ST-10000760  Office Supplies      Storage   \n",
              "\n",
              "                                        Product Name     Sales  Quantity  \\\n",
              "0                  Bush Somerset Collection Bookcase  261.9600         2   \n",
              "1  Hon Deluxe Fabric Upholstered Stacking Chairs,...  731.9400         3   \n",
              "2  Self-Adhesive Address Labels for Typewriters b...   14.6200         2   \n",
              "3      Bretford CR4500 Series Slim Rectangular Table  957.5775         5   \n",
              "4                     Eldon Fold 'N Roll Cart System   22.3680         2   \n",
              "\n",
              "   Discount    Profit  \n",
              "0      0.00   41.9136  \n",
              "1      0.00  219.5820  \n",
              "2      0.00    6.8714  \n",
              "3      0.45 -383.0310  \n",
              "4      0.20    2.5164  \n",
              "\n",
              "[5 rows x 21 columns]"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-956164de-fa20-4a08-9397-f3f2667885b9\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>Row ID</th>\n",
              "      <th>Order ID</th>\n",
              "      <th>Order Date</th>\n",
              "      <th>Ship Date</th>\n",
              "      <th>Ship Mode</th>\n",
              "      <th>Customer ID</th>\n",
              "      <th>Customer Name</th>\n",
              "      <th>Segment</th>\n",
              "      <th>Country</th>\n",
              "      <th>City</th>\n",
              "      <th>...</th>\n",
              "      <th>Postal Code</th>\n",
              "      <th>Region</th>\n",
              "      <th>Product ID</th>\n",
              "      <th>Category</th>\n",
              "      <th>Sub-Category</th>\n",
              "      <th>Product Name</th>\n",
              "      <th>Sales</th>\n",
              "      <th>Quantity</th>\n",
              "      <th>Discount</th>\n",
              "      <th>Profit</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>0</th>\n",
              "      <td>1</td>\n",
              "      <td>CA-2016-152156</td>\n",
              "      <td>11/8/2016</td>\n",
              "      <td>11/11/2016</td>\n",
              "      <td>Second Class</td>\n",
              "      <td>CG-12520</td>\n",
              "      <td>Claire Gute</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Henderson</td>\n",
              "      <td>...</td>\n",
              "      <td>42420</td>\n",
              "      <td>South</td>\n",
              "      <td>FUR-BO-10001798</td>\n",
              "      <td>Furniture</td>\n",
              "      <td>Bookcases</td>\n",
              "      <td>Bush Somerset Collection Bookcase</td>\n",
              "      <td>261.9600</td>\n",
              "      <td>2</td>\n",
              "      <td>0.00</td>\n",
              "      <td>41.9136</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>1</th>\n",
              "      <td>2</td>\n",
              "      <td>CA-2016-152156</td>\n",
              "      <td>11/8/2016</td>\n",
              "      <td>11/11/2016</td>\n",
              "      <td>Second Class</td>\n",
              "      <td>CG-12520</td>\n",
              "      <td>Claire Gute</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Henderson</td>\n",
              "      <td>...</td>\n",
              "      <td>42420</td>\n",
              "      <td>South</td>\n",
              "      <td>FUR-CH-10000454</td>\n",
              "      <td>Furniture</td>\n",
              "      <td>Chairs</td>\n",
              "      <td>Hon Deluxe Fabric Upholstered Stacking Chairs,...</td>\n",
              "      <td>731.9400</td>\n",
              "      <td>3</td>\n",
              "      <td>0.00</td>\n",
              "      <td>219.5820</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>2</th>\n",
              "      <td>3</td>\n",
              "      <td>CA-2016-138688</td>\n",
              "      <td>6/12/2016</td>\n",
              "      <td>6/16/2016</td>\n",
              "      <td>Second Class</td>\n",
              "      <td>DV-13045</td>\n",
              "      <td>Darrin Van Huff</td>\n",
              "      <td>Corporate</td>\n",
              "      <td>United States</td>\n",
              "      <td>Los Angeles</td>\n",
              "      <td>...</td>\n",
              "      <td>90036</td>\n",
              "      <td>West</td>\n",
              "      <td>OFF-LA-10000240</td>\n",
              "      <td>Office Supplies</td>\n",
              "      <td>Labels</td>\n",
              "      <td>Self-Adhesive Address Labels for Typewriters b...</td>\n",
              "      <td>14.6200</td>\n",
              "      <td>2</td>\n",
              "      <td>0.00</td>\n",
              "      <td>6.8714</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>3</th>\n",
              "      <td>4</td>\n",
              "      <td>US-2015-108966</td>\n",
              "      <td>10/11/2015</td>\n",
              "      <td>10/18/2015</td>\n",
              "      <td>Standard Class</td>\n",
              "      <td>SO-20335</td>\n",
              "      <td>Sean O'Donnell</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Fort Lauderdale</td>\n",
              "      <td>...</td>\n",
              "      <td>33311</td>\n",
              "      <td>South</td>\n",
              "      <td>FUR-TA-10000577</td>\n",
              "      <td>Furniture</td>\n",
              "      <td>Tables</td>\n",
              "      <td>Bretford CR4500 Series Slim Rectangular Table</td>\n",
              "      <td>957.5775</td>\n",
              "      <td>5</td>\n",
              "      <td>0.45</td>\n",
              "      <td>-383.0310</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>4</th>\n",
              "      <td>5</td>\n",
              "      <td>US-2015-108966</td>\n",
              "      <td>10/11/2015</td>\n",
              "      <td>10/18/2015</td>\n",
              "      <td>Standard Class</td>\n",
              "      <td>SO-20335</td>\n",
              "      <td>Sean O'Donnell</td>\n",
              "      <td>Consumer</td>\n",
              "      <td>United States</td>\n",
              "      <td>Fort Lauderdale</td>\n",
              "      <td>...</td>\n",
              "      <td>33311</td>\n",
              "      <td>South</td>\n",
              "      <td>OFF-ST-10000760</td>\n",
              "      <td>Office Supplies</td>\n",
              "      <td>Storage</td>\n",
              "      <td>Eldon Fold 'N Roll Cart System</td>\n",
              "      <td>22.3680</td>\n",
              "      <td>2</td>\n",
              "      <td>0.20</td>\n",
              "      <td>2.5164</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "<p>5 rows × 21 columns</p>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-956164de-fa20-4a08-9397-f3f2667885b9')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-956164de-fa20-4a08-9397-f3f2667885b9 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-956164de-fa20-4a08-9397-f3f2667885b9');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "variable_name": "df"
            }
          },
          "metadata": {},
          "execution_count": 8
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "df.info()"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "cjwfdKqPYBuZ",
        "outputId": "5ffc3e62-1fe7-4df8-bd50-f72bc47909f9"
      },
      "execution_count": 31,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "<class 'pandas.core.frame.DataFrame'>\n",
            "RangeIndex: 9994 entries, 0 to 9993\n",
            "Data columns (total 22 columns):\n",
            " #   Column         Non-Null Count  Dtype         \n",
            "---  ------         --------------  -----         \n",
            " 0   Row ID         9994 non-null   int64         \n",
            " 1   Order ID       9994 non-null   object        \n",
            " 2   Order Date     9994 non-null   datetime64[ns]\n",
            " 3   Ship Date      9994 non-null   object        \n",
            " 4   Ship Mode      9994 non-null   object        \n",
            " 5   Customer ID    9994 non-null   object        \n",
            " 6   Customer Name  9994 non-null   object        \n",
            " 7   Segment        9994 non-null   object        \n",
            " 8   Country        9994 non-null   object        \n",
            " 9   City           9994 non-null   object        \n",
            " 10  State          9994 non-null   object        \n",
            " 11  Postal Code    9994 non-null   int64         \n",
            " 12  Region         9994 non-null   object        \n",
            " 13  Product ID     9994 non-null   object        \n",
            " 14  Category       9994 non-null   object        \n",
            " 15  Sub-Category   9994 non-null   object        \n",
            " 16  Product Name   9994 non-null   object        \n",
            " 17  Sales          9994 non-null   float64       \n",
            " 18  Quantity       9994 non-null   int64         \n",
            " 19  Discount       9994 non-null   float64       \n",
            " 20  Profit         9994 non-null   float64       \n",
            " 21  Month          9994 non-null   period[M]     \n",
            "dtypes: datetime64[ns](1), float64(3), int64(3), object(14), period[M](1)\n",
            "memory usage: 1.7+ MB\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "df.isnull().sum()"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 774
        },
        "id": "HI2eKAjGYBrB",
        "outputId": "13f53feb-5392-4eda-c089-1c79fdcf2ccc"
      },
      "execution_count": 30,
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "Row ID           0\n",
              "Order ID         0\n",
              "Order Date       0\n",
              "Ship Date        0\n",
              "Ship Mode        0\n",
              "Customer ID      0\n",
              "Customer Name    0\n",
              "Segment          0\n",
              "Country          0\n",
              "City             0\n",
              "State            0\n",
              "Postal Code      0\n",
              "Region           0\n",
              "Product ID       0\n",
              "Category         0\n",
              "Sub-Category     0\n",
              "Product Name     0\n",
              "Sales            0\n",
              "Quantity         0\n",
              "Discount         0\n",
              "Profit           0\n",
              "Month            0\n",
              "dtype: int64"
            ],
            "text/html": [
              "<div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>0</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>Row ID</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Order ID</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Order Date</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Ship Date</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Ship Mode</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Customer ID</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Customer Name</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Segment</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Country</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>City</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>State</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Postal Code</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Region</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Product ID</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Category</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Sub-Category</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Product Name</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Sales</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Quantity</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Discount</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Profit</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Month</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div><br><label><b>dtype:</b> int64</label>"
            ]
          },
          "metadata": {},
          "execution_count": 30
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "df.duplicated().sum()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "kyO7mlKcYBop",
        "outputId": "aaeb6b71-71c1-4c96-93cd-f7e37eac482c"
      },
      "execution_count": 10,
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "np.int64(0)"
            ]
          },
          "metadata": {},
          "execution_count": 10
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "df.describe()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 320
        },
        "id": "9xvei6Z4YBmD",
        "outputId": "255369b0-877f-404f-f9cd-3f3735900bfe"
      },
      "execution_count": 9,
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "            Row ID   Postal Code         Sales     Quantity     Discount  \\\n",
              "count  9994.000000   9994.000000   9994.000000  9994.000000  9994.000000   \n",
              "mean   4997.500000  55190.379428    229.858001     3.789574     0.156203   \n",
              "std    2885.163629  32063.693350    623.245101     2.225110     0.206452   \n",
              "min       1.000000   1040.000000      0.444000     1.000000     0.000000   \n",
              "25%    2499.250000  23223.000000     17.280000     2.000000     0.000000   \n",
              "50%    4997.500000  56430.500000     54.490000     3.000000     0.200000   \n",
              "75%    7495.750000  90008.000000    209.940000     5.000000     0.200000   \n",
              "max    9994.000000  99301.000000  22638.480000    14.000000     0.800000   \n",
              "\n",
              "            Profit  \n",
              "count  9994.000000  \n",
              "mean     28.656896  \n",
              "std     234.260108  \n",
              "min   -6599.978000  \n",
              "25%       1.728750  \n",
              "50%       8.666500  \n",
              "75%      29.364000  \n",
              "max    8399.976000  "
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-0661e4b8-abfb-430d-a1b7-2cfc2469b3a3\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>Row ID</th>\n",
              "      <th>Postal Code</th>\n",
              "      <th>Sales</th>\n",
              "      <th>Quantity</th>\n",
              "      <th>Discount</th>\n",
              "      <th>Profit</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>count</th>\n",
              "      <td>9994.000000</td>\n",
              "      <td>9994.000000</td>\n",
              "      <td>9994.000000</td>\n",
              "      <td>9994.000000</td>\n",
              "      <td>9994.000000</td>\n",
              "      <td>9994.000000</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>mean</th>\n",
              "      <td>4997.500000</td>\n",
              "      <td>55190.379428</td>\n",
              "      <td>229.858001</td>\n",
              "      <td>3.789574</td>\n",
              "      <td>0.156203</td>\n",
              "      <td>28.656896</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>std</th>\n",
              "      <td>2885.163629</td>\n",
              "      <td>32063.693350</td>\n",
              "      <td>623.245101</td>\n",
              "      <td>2.225110</td>\n",
              "      <td>0.206452</td>\n",
              "      <td>234.260108</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>min</th>\n",
              "      <td>1.000000</td>\n",
              "      <td>1040.000000</td>\n",
              "      <td>0.444000</td>\n",
              "      <td>1.000000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>-6599.978000</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>25%</th>\n",
              "      <td>2499.250000</td>\n",
              "      <td>23223.000000</td>\n",
              "      <td>17.280000</td>\n",
              "      <td>2.000000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>1.728750</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>50%</th>\n",
              "      <td>4997.500000</td>\n",
              "      <td>56430.500000</td>\n",
              "      <td>54.490000</td>\n",
              "      <td>3.000000</td>\n",
              "      <td>0.200000</td>\n",
              "      <td>8.666500</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>75%</th>\n",
              "      <td>7495.750000</td>\n",
              "      <td>90008.000000</td>\n",
              "      <td>209.940000</td>\n",
              "      <td>5.000000</td>\n",
              "      <td>0.200000</td>\n",
              "      <td>29.364000</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>max</th>\n",
              "      <td>9994.000000</td>\n",
              "      <td>99301.000000</td>\n",
              "      <td>22638.480000</td>\n",
              "      <td>14.000000</td>\n",
              "      <td>0.800000</td>\n",
              "      <td>8399.976000</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-0661e4b8-abfb-430d-a1b7-2cfc2469b3a3')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-0661e4b8-abfb-430d-a1b7-2cfc2469b3a3 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-0661e4b8-abfb-430d-a1b7-2cfc2469b3a3');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "summary": "{\n  \"name\": \"df\",\n  \"rows\": 8,\n  \"fields\": [\n    {\n      \"column\": \"Row ID\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 3601.5811575098865,\n        \"min\": 1.0,\n        \"max\": 9994.0,\n        \"num_unique_values\": 6,\n        \"samples\": [\n          9994.0,\n          4997.5,\n          7495.75\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"Postal Code\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 35860.31406157157,\n        \"min\": 1040.0,\n        \"max\": 99301.0,\n        \"num_unique_values\": 8,\n        \"samples\": [\n          55190.3794276566,\n          56430.5,\n          9994.0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"Sales\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 8197.010918685499,\n        \"min\": 0.444,\n        \"max\": 22638.48,\n        \"num_unique_values\": 8,\n        \"samples\": [\n          229.85800083049827,\n          54.489999999999995,\n          9994.0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"Quantity\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 3531.848471644344,\n        \"min\": 1.0,\n        \"max\": 9994.0,\n        \"num_unique_values\": 8,\n        \"samples\": [\n          3.789573744246548,\n          3.0,\n          9994.0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"Discount\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 3533.3336684667293,\n        \"min\": 0.0,\n        \"max\": 9994.0,\n        \"num_unique_values\": 6,\n        \"samples\": [\n          9994.0,\n          0.1562027216329798,\n          0.8\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"Profit\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 5288.326642672474,\n        \"min\": -6599.978,\n        \"max\": 9994.0,\n        \"num_unique_values\": 8,\n        \"samples\": [\n          28.65689630778467,\n          8.6665,\n          9994.0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    }\n  ]\n}"
            }
          },
          "metadata": {},
          "execution_count": 9
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "total_sales = df[\"Sales\"].sum()\n",
        "\n",
        "print(\"Total Sales:\", total_sales)\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "Dc2-0K4EYBjd",
        "outputId": "160c1dfb-88ce-441a-8fd7-d9bcbc37e0f9"
      },
      "execution_count": 14,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Total Sales: 2297200.8603\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "total_profit = df[\"Profit\"].sum()\n",
        "\n",
        "print(\"Total Profit:\", total_profit)\n"
      ],
      "metadata": {
        "id": "EyggXB17be0W",
        "outputId": "1cfae9d1-70fd-417c-d6cb-e4fff5e2ef8a",
        "colab": {
          "base_uri": "https://localhost:8080/"
        }
      },
      "execution_count": 13,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Total Profit: 286397.0217\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "total_orders = df[\"Order ID\"].nunique()\n",
        "\n",
        "print(\"Total Orders:\", total_orders)\n"
      ],
      "metadata": {
        "id": "dnke6osrbew9",
        "outputId": "16ac1f05-826a-47ce-f17a-f664dde01620",
        "colab": {
          "base_uri": "https://localhost:8080/"
        }
      },
      "execution_count": 11,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Total Orders: 5009\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "category_sales = df.groupby(\"Category\")[\"Sales\"].sum()\n",
        "\n",
        "print(category_sales.sort_values(ascending=False))\n"
      ],
      "metadata": {
        "id": "tzVzGOksbeq-",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "1a059922-1ee7-4501-dbfa-1dea6fecbf08"
      },
      "execution_count": 12,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Category\n",
            "Technology         836154.0330\n",
            "Furniture          741999.7953\n",
            "Office Supplies    719047.0320\n",
            "Name: Sales, dtype: float64\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "region_sales = df.groupby(\"Region\")[\"Sales\"].sum()\n",
        "\n",
        "print(region_sales.sort_values(ascending=False))\n"
      ],
      "metadata": {
        "id": "oalCGH-kbej7",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "8e89069a-3454-4287-949c-e989fedfa348"
      },
      "execution_count": 15,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Region\n",
            "West       725457.8245\n",
            "East       678781.2400\n",
            "Central    501239.8908\n",
            "South      391721.9050\n",
            "Name: Sales, dtype: float64\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "category_sales = df.groupby(\"Category\")[\"Sales\"].sum()\n",
        "\n",
        "print(category_sales.sort_values(ascending=False))\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "sdxgvndb5KFj",
        "outputId": "a55097fa-d1b7-4ff9-dae1-53a2c1317ffc"
      },
      "execution_count": 16,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Category\n",
            "Technology         836154.0330\n",
            "Furniture          741999.7953\n",
            "Office Supplies    719047.0320\n",
            "Name: Sales, dtype: float64\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "subcategory_sales = df.groupby(\"Sub-Category\")[\"Sales\"].sum()\n",
        "\n",
        "print(subcategory_sales.sort_values(ascending=False))\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "3Jm5SZNp5J1a",
        "outputId": "5cd43650-5f66-4539-c700-ea83e0f50a05"
      },
      "execution_count": 17,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Sub-Category\n",
            "Phones         330007.0540\n",
            "Chairs         328449.1030\n",
            "Storage        223843.6080\n",
            "Tables         206965.5320\n",
            "Binders        203412.7330\n",
            "Machines       189238.6310\n",
            "Accessories    167380.3180\n",
            "Copiers        149528.0300\n",
            "Bookcases      114879.9963\n",
            "Appliances     107532.1610\n",
            "Furnishings     91705.1640\n",
            "Paper           78479.2060\n",
            "Supplies        46673.5380\n",
            "Art             27118.7920\n",
            "Envelopes       16476.4020\n",
            "Labels          12486.3120\n",
            "Fasteners        3024.2800\n",
            "Name: Sales, dtype: float64\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "import matplotlib.pyplot as plt\n",
        "import seaborn as sns\n"
      ],
      "metadata": {
        "id": "0RTlRflb5a8T"
      },
      "execution_count": 29,
      "outputs": []
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "plt.figure(figsize=(8,5))\n",
        "\n",
        "category_sales.sort_values(ascending=False).plot(\n",
        "    kind=\"bar\",\n",
        "    color=\"skyblue\"\n",
        ")\n",
        "\n",
        "plt.title(\"Sales by Product Category\")\n",
        "plt.xlabel(\"Category\")\n",
        "plt.ylabel(\"Total Sales\")\n",
        "plt.xticks(rotation=0)\n",
        "plt.show()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 389
        },
        "id": "abz-fCI25a49",
        "outputId": "280eb375-b9c3-4c4a-c2ab-29cff2005864"
      },
      "execution_count": 18,
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 800x500 with 1 Axes>"
            ],
            "image/png": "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jR071vyyFQcHhxw/a5988kmOWfPs9bRvDtehoaFyc3PT+++/r6tXr+Y4X/YtOz4+PqpZs6ZmzpypixcvmuPr1q3Tnj17bPZp2bKlMjMzc/xLxPjx42VnZ6enn376z94CG507d9b+/fs1cOBAOTg4qGPHjnneF8DtMRMNoEDp06ePLl26pOeee07Vq1dXRkaGNm3apLlz55pf3SxdD2GOjo5q3bq1Xn75ZV28eFFffPGFPD09zdnqW+ncubPmzZunXr16ac2aNWrcuLEyMzN18OBBzZs3T8uXL1f9+vU1cuRIrV+/XmFhYfLz89Pp06f16aefqly5cuY6y3+mZs2aCg0NtVniTpJGjBiRo7ZLly7mF6a88847Vt+2v6R27doKDw/X559/ruTkZDVp0kRbt27VjBkz1KZNGzVt2lTS9XufX3/9dY0aNUqtWrVSy5YttXPnTi1btixH2G/evLkeeughRUREmOHtq6++UunSpXX8+HGzzs3NTePHj1f37t3VoEEDc/3qXbt26dKlS2boDgwM1Ny5cxUVFaUGDRqoaNGiat269S1f09ixY3XkyBG99tpr+u6779SqVSsVL15cx48f1/z583Xw4EEzTLZq1Upff/213N3d5e/vr7i4OP344485lgasU6eOHBwc9MEHHyglJUVOTk7m+uRTpkxR586dVa9ePXXs2NF8nUuXLlXjxo3NMPz+++/r2WefVePGjdW1a1edP39ekyZNUs2aNW2CdevWrdW0aVO9+eab+u2331S7dm2tWLFC33//vfr162f+JSUvwsLCVLJkSc2fP19PP/10jnXWAfxN+bk0CADcbNmyZUa3bt2M6tWrG0WLFjUcHR2NypUrG3369DGSkpJsahctWmTUqlXLcHZ2NsqXL2988MEHxldffWWzlJph5FzizjAMIyMjw/jggw+Mhx9+2HBycjKKFy9uBAYGGiNGjDBSUlIMwzCMVatWGc8++6zh4+NjODo6Gj4+PsYLL7xg/Pzzz7d9HZKMyMhIY9asWUaVKlUMJycno27dujmWScuWnp5uFC9e3HB3d8+x5NutZC9xN3/+/D+ty152Lrel+q5evWqMGDHCqFChglG4cGHD19fXGDp0qHHlyhWbuszMTGPEiBFGmTJlDBcXF+OJJ54w9u7da/j5+dkscWcYhhEfH28EBQUZjo6OxkMPPWSMGzcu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t04///yzHnvsMdWtW1fR0dHy8fG55fFCQ0O1ePFitW7dWlWrVlV4eLiqV6+uFStWqFCh63fWDh06VE2aNFGrVq0UFhamNm3aqFKlSjmONWLECH377beqVauWZs6cqW+++SbHv5SOHj1ao0ePVu3atfXTTz9p0aJFKlWqVJ5ee2hoqJYsWaIVK1aoQYMGatSokcaPH2+GZA8PD33xxRdq3LixatWqpR9//FGLFy9WyZIl83T8+4mdcTfvzgeQq9mzZ6tr165KSUmxuf9uw4YNatasmU6cOCEvL6987BAAUNDY2dlpwYIFt/xW0N9++00VKlTQzp07VadOnX+0twcRHywE/gEzZ85UxYoVVbZsWe3atUuDBw/Wv/71LzNAp6en68yZMxo+fLjat29PgAYAoIDjdg7gH5CYmKh///vfqlGjhvr376/27dvr888/N8e/+eYb+fn5KTk5WWPGjMnHTgEAQF5wOwcAAABgETPRAAAAgEWEaAAAAMAiQjQAAABgESEaAAAAsIgQDQAAAFhEiAYAAAAsIkQDwH0kMTFRffr0UcWKFeXk5CRfX1+1bt1aq1atytP+MTEx8vDwuLtNAsB9gG8sBID7xG+//abGjRvLw8NDH374oQICAnT16lUtX75ckZGROnjwYH63aNnVq1dVuHDh/G4DAHJgJhoA7hOvvvqq7OzstHXrVrVt21ZVq1bVww8/rKioKG3evFmSNG7cOAUEBMjV1VW+vr569dVXdfHiRUnS2rVr1bVrV6WkpMjOzk52dnYaPny4pOtfTf/666+rbNmycnV1VVBQkNauXWtz/i+++EK+vr4qUqSInnvuOY0bNy7HrPaUKVNUqVIlOTo6qlq1avr6669txu3s7DRlyhQ988wzcnV11bvvvqvKlSvro48+sqlLSEiQnZ2dfvnllzv3BgKABYRoALgPnDt3TrGxsYqMjJSrq2uO8ewwa29vr4kTJ2rfvn2aMWOGVq9erUGDBkmSHnnkEU2YMEFubm46deqUTp06pddff12S1Lt3b8XFxenbb7/V7t271b59e7Vo0UKHDx+WJG3cuFG9evVS3759lZCQoKeeekrvvfeeTQ8LFixQ3759NWDAAO3du1cvv/yyunbtqjVr1tjUDR8+XM8995z27NmjiIgIdevWTdOnT7epmT59uh5//HFVrlz5jrx/AGCZAQC4523ZssWQZHz33XeW9ps/f75RsmRJ8/n06dMNd3d3m5pjx44ZDg4Oxh9//GGzvVmzZsbQoUMNwzCMDh06GGFhYTbjnTp1sjnWI488YvTo0cOmpn379kbLli3N55KMfv362dT88ccfhoODg7FlyxbDMAwjIyPDKFWqlBETE2PptQLAncRMNADcBwzDyFPdjz/+qGbNmqls2bIqVqyYOnfurP/973+6dOnSLffZs2ePMjMzVbVqVRUtWtR8rFu3TkeOHJEkHTp0SA0bNrTZ7+bnBw4cUOPGjW22NW7cWAcOHLDZVr9+fZvnPj4+CgsL01dffSVJWrx4sdLT09W+ffs8vWYAuBv4YCEA3AeqVKkiOzu7P/3w4G+//aZWrVrplVde0XvvvacSJUrop59+UkREhDIyMlSkSJFc97t48aIcHBwUHx8vBwcHm7GiRYve0dchKdfbUbp3767OnTtr/Pjxmj59ujp06HDLfgHgn8BMNADcB0qUKKHQ0FBNnjxZaWlpOcaTk5MVHx+vrKwsjR07Vo0aNVLVqlV18uRJmzpHR0dlZmbabKtbt64yMzN1+vRpVa5c2ebh7e0tSapWrZq2bdtms9/Nz2vUqKGNGzfabNu4caP8/f1v+/patmwpV1dXTZkyRbGxserWrdtt9wGAu4kQDQD3icmTJyszM1MNGzbUf//7Xx0+fFgHDhzQxIkTFRwcrMqVK+vq1av65JNP9Ouvv+rrr7/W1KlTbY5Rvnx5Xbx4UatWrdLZs2d16dIlVa1aVZ06dVKXLl303Xff6ejRo9q6datGjRqlpUuXSpL69OmjH374QePGjdPhw4f12WefadmyZbKzszOPPXDgQMXExGjKlCk6fPiwxo0bp++++8788OKfcXBw0EsvvaShQ4eqSpUqCg4OvrNvHgBYld83ZQMA7pyTJ08akZGRhp+fn+Ho6GiULVvWeOaZZ4w1a9YYhmEY48aNM8qUKWO4uLgYoaGhxsyZMw1Jxvnz581j9OrVyyhZsqQhyRg2bJhhGNc/zBcdHW2UL1/eKFy4sFGmTBnjueeeM3bv3m3u9/nnnxtly5Y1XFxcjDZt2hjvvvuu4e3tbdPfp59+alSsWNEoXLiwUbVqVWPmzJk245KMBQsW5Prajhw5YkgyxowZ87ffJwD4u+wMI4+fRgEAwIIePXro4MGD2rBhwx053oYNG9SsWTOdOHFCXl5ed+SYAPBX8cFCAMAd8dFHH+mpp56Sq6urli1bphkzZujTTz/928dNT0/XmTNnNHz4cLVv354ADaBA4J5oAMAdsXXrVj311FMKCAjQ1KlTNXHiRHXv3v1vH/ebb76Rn5+fkpOTNWbMmDvQKQD8fdzOAQAAAFjETDQAAABgESEaAAAAsIgQDQAAAFhEiAYAAAAsIkQDAAAAFhGiAQAAAIsI0QAAAIBFhGgAAADAov8DrFDrvJvuSKYAAAAASUVORK5CYII=\n"
          },
          "metadata": {}
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "plt.figure(figsize=(8,5))\n",
        "\n",
        "region_sales.sort_values(ascending=False).plot(\n",
        "    kind=\"bar\",\n",
        "    color=\"orange\"\n",
        ")\n",
        "\n",
        "plt.title(\"Sales by Region\")\n",
        "plt.xlabel(\"Region\")\n",
        "plt.ylabel(\"Total Sales\")\n",
        "plt.xticks(rotation=0)\n",
        "plt.show()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 389
        },
        "id": "oXKUy9CZ5nPb",
        "outputId": "61f1b9f2-29a9-4198-d19e-d86bf60c8519"
      },
      "execution_count": 28,
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 800x500 with 1 Axes>"
            ],
            "image/png": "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DRo0kLOzs3x9fRUaGqrNmzeX2jGYe/8MS9zhqgsODtbp06e1fft2denSRZL09ddfy9fXV1u3btW5c+fk4uIiSVq/fr0aNGigJk2alGXLuE706tVLH3zwgd02lnpCSR06dEi33HKLPD099dprr6l169Y6f/68Vq9eraioKO3bt++a9WIYhgoKClSlCn9tVxbh4eHKz8/X/PnzdcMNNygjI0Nr167V//73v7JuDUUM4BqoW7euMWXKFPP9mDFjjKioKKNly5bG+vXrze233367ERERYRQUFBgvv/yy0ahRI8PFxcVo06aNsXTpUrPuxIkTxoMPPmjUqVPHcHFxMZo2bWq8//77hmEYhiS7V9euXa/VaaIciYiIMO6+++6/HH/jjTeMVq1aGdWqVTPq169vDB061Dh16pQ5fujQIaN3796Gp6enUa1aNSMgIMCIj483UlNTi82xiIiIq39CuObuvPNOo169esbp06eLjZ08edL838jISKNOnTpGjRo1jODgYCMlJcWsmzhxotG2bVtjwYIFRsOGDQ13d3djwIABRk5OjmEYf8zTP8+n1NRUY/369YYk48svvzQ6dOhgVK1a1Vi/fr3x888/G3379jW8vb0NNzc3o1OnTkZiYqJdbw0bNjSmTZt21b4XXH0nT540JBkbNmz4y5pff/3V6Nu3r+Hm5mbUqFHDuO+++4z09HRz/FJ/Bo4YMcL8O/Fyc2/NmjVGx44dDVdXVyMoKMjYt2/f1TjVCo3bOXBNBAcHa/369eb79evXq1u3buratau5/ezZs9q6dauCg4M1ZcoULViwQHPnztXu3bsVHR2thx56SBs3bpQk/ec//9GePXu0atUq7d27V3PmzFGdOnUkSdu2bZMkrVmzRkePHtWyZcuu8dmiInBwcNBbb72l3bt3a/78+Vq3bp3GjBljjkdFRSkvL0+bNm3Szp079eqrr6p69ery9/fXp59+Kknav3+/jh49qhkzZpTVaeAqOXHihBISEhQVFSU3N7di456enpKk++67T8eOHdOqVauUnJysDh06qEePHjpx4oRZ+8svv2j58uVauXKlVq5cqY0bN+qVV16RJM2YMUNBQUF6/PHHdfToUR09elT+/v7mZ8eNG6dXXnlFe/fuVZs2bXT69GndddddWrt2rb7//nv16tVLffr0UVpa2tX9QnBNVa9eXdWrV9fy5cuVl5dXbLywsFB33323Tpw4oY0bNyoxMVEHDx7UgAEDSnyMy8295557Tm+88Ya2b9+uKlWqaMiQIaVybteVsk7xqBzee+89w83NzTh//ryRk5NjVKlSxTh27JixaNEi4/bbbzcMwzDWrl1rSDIOHTpkVKtWzdiyZYvdPiIjI40HHnjAMAzD6NOnjzF48OBLHqvoSuH3339/Vc8J5VtERITh6OhouLm52b1eeumlS9YvXbrUqF27tvm+devWxqRJky5ZW3SlpuhqJK4/W7duNSQZy5Yt+8uar7/+2nB3dzfOnTtnt71JkybGO++8YxjGH1eiq1WrZl55NgzDGD16tBEYGGi+79q1qzFixAi7fRTNseXLl1+215tuusl4++23zfdcib4+fPLJJ0bNmjUNFxcX41//+pcxfvx444cffjAMwzC++uorw9HR0UhLSzPrd+/ebUgytm3bZhjG5a9EG8bfz701a9aY2+Lj4w1JxtmzZ0v3JCs4bq7CNdGtWzfl5ubqu+++08mTJ3XjjTfKy8tLXbt21eDBg3Xu3Dlt2LBBN9xwg06fPq0zZ87ojjvusNtHfn6+2rdvL0kaOnSowsPDtWPHDvXs2VP9+vXTv/71r7I4NZRjwcHBmjNnjt22WrVqSfrjv1RMmTJF+/btU05Oji5cuKBz587pzJkzqlatmp5++mkNHTpUX331lUJCQhQeHq42bdqUxWmgDBgl+GG+P/zwg06fPq3atWvbbT979qzdw9GNGjVSjRo1zPd169bVsWPHStRHp06d7N6fPn1akyZNUnx8vI4ePaoLFy7o7NmzXIm+DoWHhyssLExff/21vv32W61atUpTp07VvHnzlJOTI39/f7srxwEBAfL09NTevXvVuXPnf3z8i/+8q1u3riTp2LFjatCgwT/e9/WCEI1romnTpqpfv77Wr1+vkydPqmvXrpIkPz8/+fv7a8uWLVq/fr26d++u06dPS5Li4+NVr149u/0UPRR255136tdff9WXX36pxMRE9ejRQ1FRUXr99dev7YmhXHNzc1PTpk2LbT906JB69+6toUOH6qWXXlKtWrX0zTffKDIyUvn5+apWrZoee+wxhYaGKj4+Xl999ZWmTJmiN954Q8OHDy+DM8G11qxZM9lstr99ePD06dOqW7euNmzYUGys6HYPSapatardmM1mU2FhYYn6+POtJM8884wSExP1+uuvq2nTpnJ1dVX//v2Vn59fov2hYnFxcdEdd9yhO+64Q//5z3/02GOPaeLEiRo1atRlP+vg4FDsH4Pnz58v8bEvnrc2m02SSjxvKwvuicY1ExwcrA0bNmjDhg12S9vdfvvtWrVqlbZt26bg4GAFBATI2dlZaWlpatq0qd3r4n91e3l5KSIiQh999JGmT5+ud999V5Lk5OQkSSooKLim54eKIzk5WYWFhXrjjTfUpUsX3XjjjTpy5EixOn9/fz311FNatmyZRo0apffee08Sc6wyqFWrlkJDQzVr1izl5uYWG8/KylKHDh2Unp6uKlWqFPuzqugZjZJwcnIq8VzavHmzHn30Ud1zzz1q3bq1fH19dejQoRIfCxVbQECAcnNz1bJlSx0+fFiHDx82x/bs2aOsrCwFBARI+uPvyKNHj9p9/s9Lv1qZeyiOEI1rJjg4WN98841SUlLMK9GS1LVrV73zzjvKz89XcHCwatSooWeeeUbR0dGaP3++fvnlF+3YsUNvv/225s+fL0mKjY3V559/rp9//lm7d+/WypUr1bJlS0mSt7e3XF1dlZCQoIyMDGVnZ5fJ+aLs5eXlKT093e51/PhxNW3aVOfPn9fbb7+tgwcP6sMPP9TcuXPtPjty5EitXr1aqamp2rFjh9avX2/OsYYNG8pms2nlypXKzMw0/+sJri+zZs1SQUGBbr75Zn366ac6cOCA9u7dq7feektBQUEKCQlRUFCQ+vXrp6+++kqHDh3Sli1b9Nxzz2n79u0lPk6jRo20detWHTp0SMePH//bq33NmjXTsmXLlJKSoh9++EEPPvggVwevQ//73//UvXt3ffTRR/rxxx+VmpqqpUuXaurUqbr77rsVEhKi1q1ba9CgQdqxY4e2bdumRx55RF27djVvAerevbu2b9+uBQsW6MCBA5o4caJ27dpldxwrcw+XUNY3ZaPyKHrgr0WLFnbbDx06ZEgymjdvbm4rLCw0pk+fbjRv3tyoWrWq4eXlZYSGhhobN240DMMwXnjhBaNly5aGq6urUatWLePuu+82Dh48aH7+vffeM/z9/Q0HBweWuKukLrV808Xz7M033zTq1q1ruLq6GqGhocaCBQvsHhYcNmyY0aRJE8PZ2dnw8vIyHn74YeP48ePm/idPnmz4+voaNpuNJe6uY0eOHDGioqKMhg0bGk5OTka9evWMvn37mktz5uTkGMOHDzf8/PyMqlWrGv7+/sagQYPMB76Klri72LRp04yGDRua7/fv32906dLFcHV1LbbM2J8fXk1NTTWCg4MNV1dXw9/f35g5c2axh8N4sLDiO3funDFu3DijQ4cOhoeHh1GtWjWjefPmxoQJE4wzZ84YhnH5Je4MwzBiY2MNHx8fw8PDw4iOjjaGDRtm93diSefe999/b47j/9gMowRPTwAAAAAwcTsHAAAAYBEhGgAAALCIEA0AAABYRIgGAAAALCJEAwAAABYRogEAAACLCNEAAACARYRoAAAAwCJCNACg1MTFxcnT07Os2wCAq44QDQCVxKOPPiqbzSabzaaqVauqcePGGjNmjM6dO1dqxxgwYIB++umnUtsfAJRXVcq6AQDAtdOrVy998MEHOn/+vJKTkxURESGbzaZXX321VPbv6uoqV1fXUtkXAJRnXIkGgErE2dlZvr6+8vf3V79+/RQSEqLExERJUmFhoaZMmaLGjRvL1dVVbdu21SeffGL3+S+++ELNmjWTi4uLgoODNX/+fNlsNmVlZUm69O0cc+bMUZMmTeTk5KTmzZvrww8/tBu32WyaN2+e7rnnHlWrVk3NmjXTF198cdW+AwAoDYRoAKikdu3apS1btsjJyUmSNGXKFC1YsEBz587V7t27FR0drYceekgbN26UJKWmpqp///7q16+ffvjhBz355JN67rnn/vYYn332mUaMGKFRo0Zp165devLJJzV48GCtX7/eru7555/X/fffrx9//FF33XWXBg0apBMnTlydEweAUmAzDMMo6yYAAFffo48+qo8++kguLi66cOGC8vLy5ODgoCVLlqh3796qVauW1qxZo6CgIPMzjz32mM6cOaNFixZp3Lhxio+P186dO83xCRMm6KWXXtLJkyfl6empuLg4jRw50rwyfcstt+imm27Su+++a37m/vvvV25uruLj4yX9cSV6woQJeuGFFyRJubm5ql69ulatWqVevXpdg28GAKzjnmgAqESCg4M1Z84c5ebmatq0aapSpYrCw8O1e/dunTlzRnfccYddfX5+vtq3by9J2r9/vzp37mw3fvPNN//t8fbu3asnnnjCbtstt9yiGTNm2G1r06aN+Ws3Nze5u7vr2LFjls8PAK4VQjQAVCJubm5q2rSpJOn9999X27Zt9d///letWrWSJMXHx6tevXp2n3F2dr7qfVWtWtXuvc1mU2Fh4VU/LgBcKUI0AFRSDg4OevbZZxUTE6OffvpJzs7OSktLU9euXS9Z37x5c3355Zd227777ru/PUbLli21efNmRUREmNs2b96sgICAf34CAFCGCNEAUIndd999Gj16tN555x0988wzio6OVmFhoW699VZlZ2dr8+bNcnd3V0REhJ588km9+eabGjt2rCIjI5WSkqK4uDhJf1w5vpTRo0fr/vvvV/v27RUSEqIVK1Zo2bJlWrNmzTU8SwAofYRoAKjEqlSpomHDhmnq1KlKTU2Vl5eXpkyZooMHD8rT01MdOnTQs88+K0lq3LixPvnkE40aNUozZsxQUFCQnnvuOQ0dOvQvb/no16+fZsyYoddff10jRoxQ48aN9cEHH6hbt27X8CwBoPSxOgcA4Iq99NJLmjt3rg4fPlzWrQDANcWVaABAic2ePVudO3dW7dq1tXnzZr322msaNmxYWbcFANccIRoAUGIHDhzQiy++qBMnTqhBgwYaNWqUxo8fX9ZtAcA1x+0cAAAAgEX82G8AAADAIkI0AAAAYBEhGgAAALCIEA0AAABYRIgGAAAALCJEAwAAABYRogEAAACLCNEAAACARf8fYh7QDwDDfg4AAAAASUVORK5CYII=\n"
          },
          "metadata": {}
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "top_products = df.groupby(\"Product Name\")[\"Sales\"].sum()\n",
        "\n",
        "top_products = top_products.sort_values(\n",
        "    ascending=False\n",
        ").head(10)\n",
        "\n",
        "plt.figure(figsize=(10,6))\n",
        "top_products.sort_values().plot(kind=\"barh\", color=\"green\")\n",
        "\n",
        "plt.title(\"Top 10 Products by Sales\")\n",
        "plt.xlabel(\"Total Sales\")\n",
        "plt.ylabel(\"Product Name\")\n",
        "plt.show()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 245
        },
        "id": "8qtwfqLT5nML",
        "outputId": "82015915-ced2-487a-fd93-4ccc96366478"
      },
      "execution_count": 27,
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 1000x600 with 1 Axes>"
            ],
            "image/png": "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4OzsjPv378PPzw/m5uZo164dnj9/jiNHjggZim5ubvjjjz/g6ekJU1NT+Pv7w9zcHEeOHJG4Jb+wDRs24OPHj5g9ezb09PSEV8GDnQBg5cqV+Pz5M7p06SLRpnAwMDg4GMOHD8eAAQPQuHFjZGVl4dChQxL1SKOjo2Fubo42bdqgffv2aNGiBdasWVPsuD5//ozffvsN3t7exa739vbGxo0bkZOTg/nz58PJyQmenp5wdXVFixYt0LBhwyLbdOnSRahVXBAILlDWNVMeWlpaOHbsGLKysuDs7IyGDRti7dq1QhmCfv36Yd26dYiMjISVlRWcnZ0RFRUlZLiqqKjgjz/+wNWrV2FnZ4dJkyZh7ty5Ze63SZMmuHDhAurVq4f+/fvDwsICHTt2xPXr17F48WIA+dfz4cOH8ebNGzRu3BhdunRBmzZtsGzZMom+2rRpAxMTE7Rs2RLdu3dHx44dERoaWuK+IyMj4efnhzFjxsDMzAxeXl5ISkpC7dq1KzR3RERERERE30MkluaTVoiISCoSExPRokUL3L17V+JhYUT/KwICApCRkYHdu3dX6jgyMzPz/wAxAcCPfy4bERERERH9f+Kp/6yQZcHvBu/evRMSn0rCh2YREf0D7Nq1CyoqKjAxMcHdu3cxYsQIODo6MthKRERERERE9C/DgCsR0T/A+/fvMX78eKSlpaF69epwdXVFeHh4ZQ+LiIiIiIiIiCqIJQWIiIiISsCSAkRERERElePfXFKAD80iIiIiIiIiIiIikhKWFCAiIiIqw7uJZf8Vm4iIiIiICGCGKxEREREREREREZHUMOBKREREREREREREJCUMuBIRERERERERERFJCQOuRERERERERERERFLCgCsRERERERERERGRlDDgSkRERERERERERCQlDLgSERERERERERERSQkDrkRERERERERERERSwoArERERERERERERkZQw4EpEREREREREREQkJQy4EhEREREREREREUkJA65EREREREREREREUsKAKxEREREREREREZGUMOBKREREREREREREJCUMuBIRERERERERERFJCQOuRERERERERERERFLCgCsRERERERERERGRlDDgSkRERERERERERCQlDLgSERERERERERERSQkDrkRERERERERERERSwoArERERERERERERkZQw4EpEREREREREREQkJXKVPQAiIiKifzr12eqAQmWPgojon0c8VVzZQyAiIvrHYYYrERERERERERERkZQw4EpEREREREREREQkJQy4EhEREREREREREUkJA65EREREREREREREUsKAKxEREREREREREZGUMOBKREREREREREREJCX/6oCrSCTC7t27AQAPHz6ESCRCcnJypY6JJBU+R383FxcXjBw5slL2LS0BAQHw8vKSap9/12elMs/994qKioKGhsYP6Ts0NBS2trbf3Y+hoSEWL14svP83z3dpvj7Or/0Tf/YnJCRAJBIhIyOj1HZlHdt/jTSuUWmdb2l9DomIiIiIiIpTqQHXgIAAiESiIq+7d+9W5rD+FgW/kBe8dHR04O3tjfv37wttDA0NhfWysrLQ19dHYGAg3r59K7Qp+OXz69fZs2cl9rdjxw6Ym5tDQUEBVlZWOHDggMR6sViMkJAQ6OnpQVFREa6urkhNTS31GEo6f+7u7lKYoeJV5Bf2mJgYTJ8+/Zv35eLiIhyTgoIC6tevjxUrVnxzf3+XqKgoYdwyMjKoVasW+vTpg5cvX/6Q/ZUUuEhPT0e7du2+q+/4+Hi0b98eWlpaUFJSQv369TFmzBg8ffr0u/r9UQp/DuTk5FC7dm2MHj0a2dnZQpuxY8ciLi5O6vuWxnyXR0k/Y7Kzs6GlpQWRSISEhIQfPo4CBgYGSE9PR4MGDf62fZbFwcEB6enpUFdXByDdAH7Bz91BgwYVWTd06FCIRCIEBARIZV9/t6+/U7S0tODu7o6UlBShzT/xfBMREREREX2t0jNc3d3dkZ6eLvEyMjKq7GH9bW7fvo1nz55hx44duH79Ojw9PZGbmyusnzZtGtLT05GWlobo6GicOHECQUFBRfo5evSoxBw2bNhQWHf69Gn4+PggMDAQly9fhpeXF7y8vHDt2jWhzbx587B06VKsWrUK586dg7KyMtzc3PDp06dSx1/c+duyZYsUZubbff78GQCgqakJVVXV7+qrf//+SE9Px40bN9CtWzcMHTq00o+vPNTU1JCeno4nT55g7dq1OHjwIHr37v23jkFXVxfy8vLfvP3q1avh6uoKXV1d7Ny5Ezdu3MCqVavw7t07hIeHS3Gk0hUZGYn09HQ8ePAAK1aswKZNmzBjxgxhvYqKCrS0tKS+3++d74owMDBAZGSkxLJdu3ZBRUXlb9l/YbKystDV1YWcnNzfvu+SVK1aFbq6uhCJRD+kfwMDA2zduhV//fWXsOzTp0/YvHkzateu/UP2+Xcp/J0SFxcHOTk5dOjQQVj/TzzfREREREREX6v0gKu8vDx0dXUlXrKysgCAPXv2wN7eHgoKCqhbty7CwsLw5cuXcvd9/PhxNGnSBPLy8tDT08OECROE7fft2wcNDQ0huJmcnAyRSIQJEyYI2/fr1w+9evUS3p86dQpOTk5QVFSEgYEBgoKC8OHDB2H9ihUrYGJiAgUFBejo6KBLly5ljrFGjRrQ09NDy5YtERISghs3bkhk+KqqqkJXVxc1a9ZEq1at4O/vj0uXLhXpR0tLS2IOq1SpIqxbsmQJ3N3dMW7cOFhYWGD69Omwt7fHsmXLAORnty5evBiTJ09Gp06dYG1tjY0bN+LZs2dlZpMWd/6qVatWYvvHjx+jW7du0NDQgKamJjp16oSHDx9KtImIiIClpaVw3oYNGwYgP+MXADp37gyRSCS8L8iwXLduHYyMjKCgoACgaEmB7OxsjB8/HgYGBpCXl0e9evWwfv36Uo9PSUkJurq6qFu3LkJDQ2FiYoK9e/cK4/n6dmBbW1uEhoYK70UiEdatW4fOnTtDSUlJYvsC169fR4cOHaCmpgZVVVU4OTnh3r17Em0WLFgAPT09aGlpYejQocjJySl13CKRCLq6utDX10e7du0QFBSEo0ePSgRoCuTm5iIwMBBGRkZQVFSEmZkZlixZItEmISEBTZo0gbKyMjQ0NODo6IhHjx4hKioKYWFhuHLlipCVFhUVJYyh8PXz5MkT+Pj4QFNTE8rKymjUqBHOnTtX7PifPHmCoKAgBAUFISIiAi4uLjA0NETLli2xbt06hISECG137twpXC+GhoZFgrGGhoaYMWMG/Pz8oKKigjp16mDv3r149eoVOnXqBBUVFVhbW+PChQtFxrF7927hM+3m5obHjx+XOu8AoKGhAV1dXRgYGKBDhw7o1KmTxGf264zggrIRpZ3jly9fwtPTE4qKijAyMkJ0dHSR/RZXYiUmJgatWrWCkpISbGxscObMGYlt1q5dCwMDAygpKaFz585YuHBhuTIx/f39iwT8IiIi4O/vX6Tt+PHjYWpqCiUlJdStWxdTpkwpcv3+8ccfaNy4MRQUFFC9enV07txZYv3Hjx/Rt29fqKqqonbt2lizZo2w7utbzAvuHoiLi0OjRo2gpKQEBwcH3L59W6LPiny/XLt2DTIyMnj16hUA4M2bN5CRkUGPHj2ENjNmzECLFi0kxpCRkYGEhAT06dMH7969Ez4jhX9GlHZsJbG3t4eBgQFiYmKEZTExMahduzbs7Owk2h46dAgtWrSAhoYGtLS00KFDB4mfL+W5VorLYl+8eLHwMxgAkpKS0LZtW1SvXh3q6upwdnYu9ruqLIW/U2xtbTFhwgQ8fvxYmPtvPd9z5syBjo4OVFVVERgYWOYfE4mIiIiIiL5HpQdcS3Ly5En4+flhxIgRuHHjBlavXo2oqCjMnDmzXNs/ffoU7du3R+PGjXHlyhWsXLkS69evFzLNnJyc8P79e1y+fBlAfnC2evXqErfCHj9+HC4uLgCAe/fuwd3dHd7e3khJScG2bdtw6tQpIRh44cIFBAUFYdq0abh9+zYOHTqEli1bVuiYFRUVAfxfhmZxx/THH3+gadOmRdZ17NgRNWrUQIsWLYoE9M6cOQNXV1eJZW5ubsIv1A8ePMDz588l2qirq6Np06ZFAjTfIycnB25ublBVVcXJkyeRmJgIFRUVuLu7C8e8cuVKDB06FAMGDMDVq1exd+9e1KtXD0D+L/TA/2UQFrwHgLt372Lnzp2IiYkpsbafn58ftmzZgqVLl+LmzZtYvXp1hTPyFBUVSzw/JQkLC0O3bt2QkpKC9u3bw9fXF2/evAGQf05btmwJeXl5HDt2DBcvXkTfvn0lAj/x8fG4d+8e4uPjsWHDBkRFRQlBzYqMOy8vr9iAUl5eHmrVqoUdO3bgxo0bCAkJwS+//ILt27cDAL58+QIvLy84OzsjJSUFZ86cwYABAyASidC9e3eMGTMGlpaWQlZa9+7di+wjKysLzs7OePr0Kfbu3YsrV64gODgYeXl5xY53x44d+Pz5M4KDg4tdXxAUvHjxIrp164YePXrg6tWrCA0NxZQpU4rMz6JFi+Do6IjLly/Dw8MDvXv3hp+fH3r16oVLly7B2NgYfn5+EIvFwjYfP37EzJkzsXHjRiQmJiIjI0MiwFYed+7cwbFjx4r9zBZW1jkOCAjA48ePER8fj99//x0rVqwoV4mISZMmYezYsUhOToapqSl8fHyEayAxMRGDBg3CiBEjkJycjLZt25b752vDhg1haGiInTt3AgDS0tJw4sSJYrOoVVVVERUVhRs3bmDJkiVYu3YtFi1aJKzfv38/OnfujPbt2+Py5cuIi4tDkyZNJPoIDw9Ho0aNcPnyZQwZMgSDBw8uElAr7tjDw8Nx4cIFyMnJoW/fvsK6in6/WFpaQktLC8ePHxe2L/wekPy+KMzBwQGLFy8Wss7T09MxduzY7zo2AOjbt69ElnFERAT69OlTpN2HDx8wevRoXLhwAXFxcZCRkUHnzp2LfPZKu1bK4/379/D398epU6dw9uxZmJiYoH379nj//n25+/haVlYWfvvtN9SrV6/MrPDSzvf27dsRGhqKWbNm4cKFC9DT0yu1PEx2djYyMzMlXkRERERERBVR6ffk7du3TyLo1a5dO+zYsQNhYWGYMGGCkDFVt25dTJ8+HcHBwZg6dWqZ/a5YsQIGBgZYtmwZRCIRzM3N8ezZM4wfPx4hISFQV1eHra0tEhIS0KhRIyQkJGDUqFEICwtDVlYW3r17h7t378LZ2RkAMHv2bPj6+goZkyYmJli6dCmcnZ2xcuVKpKWlQVlZGR06dICqqirq1KlTJNOoNOnp6ViwYAFq1qwJMzMzYfn48eMxefJk5Obm4tOnT2jatCkWLlworFdRUUF4eDgcHR0hIyODnTt3wsvLC7t370bHjh0BAM+fP4eOjo7E/nR0dPD8+XNhfcGyktqU5OvzBwC//PILfvnllyJtt23bhry8PKxbt0641TYyMhIaGhpISEjATz/9hBkzZmDMmDEYMWKEsF3jxo0BANra2gD+L4OwsM+fP2Pjxo1Cm6/duXMH27dvR2xsrBBYrlu3bqnHVlhubi62bNmClJQUDBgwoNzbAfnBMh8fHwDArFmzsHTpUpw/fx7u7u5Yvnw51NXVsXXrViEr2dTUVGL7atWqYdmyZZCVlYW5uTk8PDwQFxeH/v37l2v/qampWLVqFRo1agRVVVX8+eefEuurVKmCsLAw4b2RkRHOnDmD7du3o1u3bsjMzMS7d+/QoUMHGBsbAwAsLCyE9ioqKpCTkytyTgrbvHkzXr16haSkJGhqagKAEEgvacxqamrQ09Mr9dgWLlyINm3aYMqUKQDy5+7GjRuYP3++RB3L9u3bY+DAgQCAkJAQrFy5Eo0bN0bXrl0B5H/OmjdvjhcvXgjHkZOTg2XLlgnB0g0bNsDCwgLnz58vEhAszMfHB7Kysvjy5Quys7PRoUMHTJw4sdTjKO0c37lzBwcPHsT58+eFz8L69eslzkFJxo4dCw8PDwD5gX9LS0vcvXsX5ubm+PXXX9GuXTsh+GdqaorTp09j3759ZfYL5Af8IiIi0KtXL0RFRaF9+/bFfv4mT54s/NvQ0BBjx47F1q1bhWD6zJkz0aNHD4lr0MbGRqKP9u3bY8iQIQDyz9WiRYsQHx8v8bPyazNnzhR+fk+YMAEeHh749OkTFBQUKvz9IhKJ0LJlSyQkJKBLly5C1uq6detw69YtGBsb4/Tp08X+gaBq1apQV1cXss6/9i3HBgC9evXCxIkT8ejRIwD5AfStW7cWqZ/r7e0t8T4iIgLa2tq4ceOGRB3U0q6V8mjdurXE+zVr1kBDQwPHjx+XKAlQlsLfKR8+fICenh727dsHGZnS/z5c2vlevHgxAgMDERgYCCA/G/no0aMlZrnOnj1b4nokIiIiIiKqqErPcG3VqhWSk5OF19KlSwEAV65cwbRp06CioiK8Cuppfvz4scx+b968iebNm0vU0HN0dERWVhaePHkCAHB2dkZCQgLEYjFOnjyJn3/+GRYWFjh16hSOHz8OfX19mJiYCOOJioqSGI+bmxvy8vLw4MEDtG3bFnXq1EHdunXRu3dvREdHl2uctWrVgrKyMvT19fHhwwfs3LkTVatWFdaPGzcOycnJSElJER604+HhIZRCqF69OkaPHo2mTZuicePGmDNnDnr16oX58+eX8wx8n6/PX3JycrEPcwHy5/Du3btQVVUV5lBTUxOfPn3CvXv38PLlSzx79gxt2rSp8Djq1KlTYrAVyC8ZISsrK/xCXl4rVqyAiooKFBUV0b9/f4waNQqDBw+uUB/W1tbCv5WVlaGmpiZkJyYnJ8PJyUmiBMTXLC0thTIbAKCnp1dmduO7d++goqICJSUlmJmZQUdHp9jb0AssX74cDRs2hLa2NlRUVLBmzRqkpaUByK+FGxAQADc3N3h6emLJkiVIT08v17EXSE5Ohp2dnRBsLYtYLC5X/cubN2/C0dFRYpmjoyNSU1MlaiEXPgcFf1iwsrIqsqzwvMrJyQkBTgAwNzeHhoYGbt68WeqYFi1ahOTkZFy5cgX79u3DnTt3yqyfW9o5vnnzJuTk5CTqMheMpSyFj7sgeF3Q7+3bt4sEjksLJH+tV69eOHPmDO7fv4+oqCiJjMLCtm3bBkdHR+jq6kJFRQWTJ08Wri0g/9oo6zNf+DgKApdlfQZKO/Zv+X4p+L4A8rNZW7duLQRhk5KSkJOTU+RaLI9vOTYg/w9QHh4eiIqKQmRkJDw8PFC9evUi7VJTU+Hj44O6detCTU1NKANQ+Bx8PY6v56s8Xrx4gf79+8PExATq6upQU1NDVlZWkf2UpfB3yvnz5+Hm5oZ27doJgeWSlDb+mzdvFskyb968eYl9TZw4Ee/evRNe5SklQkREREREVFilZ7gqKysXm+mWlZWFsLAw/Pzzz0XWFdTo/F4uLi6IiIjAlStXUKVKFZibm8PFxQUJCQl4+/atRHAuKysLAwcOLPaBVbVr10bVqlVx6dIlJCQk4MiRIwgJCUFoaCiSkpJKDYycPHkSampqqFGjRrEPeKpevbowPyYmJli8eDGaN2+O+Pj4ImUCCjRt2hSxsbHCe11dXbx48UKiTeFMvoL/vnjxQiKj8MWLF8U+fb6wks5fcbKystCwYcNiA3/a2tplZjCVNY7SFJRrqChfX19MmjQJioqK0NPTkxijjIyMxC3oAIqtrfp1MFUkEgm385ZnXKVtXxJVVVVcunQJMjIy0NPTK3U/W7duxdixYxEeHo7mzZtDVVUV8+fPl6ivGhkZiaCgIBw6dAjbtm3D5MmTERsbi2bNmpU5fqDi829qaop3794hPT29zCzX8ig8hwWB3OKWlTWv5aGrqyt8JszMzPD+/Xv4+PhgxowZJX5WvuUcl8ePOkYAQj3QgnqY7dq1K3L7+JkzZ+Dr64uwsDC4ubkJ2dyF6+z+qM9Aacf+Ld8vBTWhU1NTcePGDbRo0QK3bt0Svi8K6odW1Pec+759+wplbZYvX15sG09PT9SpUwdr166Fvr4+8vLy0KBBgyKlUUqbr/L8rPP398eff/6JJUuWoE6dOpCXl0fz5s0rXILl6++UdevWQV1dHWvXrpV4+NzXpHmty8vL/20PoCMiIiIiov+mSs9wLYm9vT1u376NevXqFXmVJzBnYWGBM2fOSPySmJiYCFVVVdSqVQvA/9VxXbRokRBcLQi4JiQkSNTjs7e3x40bN4odT0FGqpycHFxdXTFv3jykpKTg4cOHOHbsWKnjNDIygrGxcbHB1uIUZMEV9/CjAsnJyRJBqubNmwvZsQViY2OFDB8jIyPo6upKtMnMzMS5c+dKzQKqKHt7e6SmpqJGjRpF5lBdXR2qqqowNDQsMtbCqlSpIpG5WF5WVlbIy8uTqLlYHurq6qhXrx5q1qxZ5LrT1taWyPTMzMzEgwcPKtS/tbU1Tp48WeZDsCpKRkYG9erVQ926dcsMaCUmJsLBwQFDhgyBnZ0d6tWrV+ShXQBgZ2eHiRMn4vTp02jQoAE2b94MIP+W6bLOibW1NZKTk4XatWXp0qULqlatinnz5hW7PiMjA0D+5zwxMbHI8ZiamkpkjH6LL1++SDxI6/bt28jIyCjXrfyFleczWxpzc3N8+fIFFy9eLDKW72FmZiZRBxlAkfdl6du3LxISEuDn51fsfJ8+fRp16tTBpEmT0KhRI5iYmBTJVLS2ti71M/8jfMv3i5WVFapVq4YZM2bA1tYWKioqcHFxwfHjx4t8X3ytPJ+Rb1FQ/7qgPvbX/vzzT9y+fRuTJ09GmzZtYGFhgbdv31Z4P9ra2nj+/LnE9+nXtbITExMRFBSE9u3bCw+xe/36dYX39TWRSAQZGZlv/vwA+T8nvn5A39mzZ793aERERERERCWq9AzXkoSEhKBDhw6oXbs2unTpAhkZGVy5cgXXrl0rNculwJAhQ7B48WIMHz4cw4YNw+3btzF16lSMHj1a+IW6WrVqsLa2RnR0NJYtWwYAaNmyJbp164acnByJDNfx48ejWbNmGDZsGPr16wdlZWXcuHEDsbGxWLZsGfbt24f79++jZcuWqFatGg4cOIC8vLwy6/CV5f3798Ivuo8fP0ZwcDC0tbXh4OAAIL+uZNWqVYV6sTExMYiIiMC6deuEPkaMGAFnZ2eEh4fDw8MDW7duxYULF4SnYYtEIowcORIzZsyAiYkJjIyMMGXKFOjr68PLy6vU8WVnZxep8yonJ1fsra2+vr6YP38+OnXqhGnTpqFWrVp49OgRYmJiEBwcjFq1aiE0NBSDBg1CjRo1hIy5xMREDB8+HACEgKyjoyPk5eVRrVq1cs2joaEh/P390bdvXyxduhQ2NjZ49OgRXr58iW7dupWrj6+1bt0aUVFR8PT0hIaGBkJCQioc5Bs2bBh+/fVX9OjRAxMnToS6ujrOnj2LJk2afPe1U14mJibYuHEjDh8+DCMjI2zatAlJSUkwMjICkP9QtTVr1qBjx47Q19fH7du3kZqaCj8/PwD5c/vgwQMkJyejVq1aUFVVLZId5uPjg1mzZsHLywuzZ8+Gnp4eLl++DH19/WKD+gYGBli0aBGGDRuGzMxM+Pn5wdDQEE+ePMHGjRuF2sVjxoxB48aNMX36dHTv3h1nzpzBsmXLSn0gTnlVqVIFw4cPx9KlSyEnJ4dhw4ahWbNmZd52n5GRgefPnyMvLw+pqamYNm0aTE1NKxyoLWBmZgZ3d3cMHDgQK1euhJycHEaOHPnNWdsFhg8fjpYtW2LhwoXw9PTEsWPHcPDgwXKVcijg7u6OV69eQU1Nrdj1JiYmSEtLw9atW9G4cWPs378fu3btkmgzdepUtGnTBsbGxujRowe+fPmCAwcOYPz48d91fKX5lu+Xgjqu0dHRQt1ba2trZGdnIy4uDqNHjy5xf4aGhsjKykJcXBxsbGygpKT0TdmwX5OVlRVKXBT3s6datWrQ0tLCmjVroKenh7S0NEyYMKHC+3FxccGrV68wb948dOnSBYcOHcLBgwclzruJiQk2bdqERo0aITMzE+PGjfuma7Twd8rbt2+xbNkyZGVlwdPTs8J9FRgxYgQCAgLQqFEjODo6Ijo6GtevX69QHW8iIiIiIqKK+MdmuLq5uWHfvn04cuQIGjdujGbNmmHRokWoU6dOubavWbMmDhw4gPPnz8PGxgaDBg1CYGCgxANcgPy6fLm5uUJ2kqamJurXrw9dXV2JgJe1tTWOHz+OO3fuwMnJCXZ2dggJCYG+vj6A/Ac5xcTEoHXr1rCwsMCqVauwZcsWWFpaftc8hISEQE9PD/r6+ujQoQOUlZVx5MgRiSc2T58+HQ0bNkTTpk2xZ88ebNu2TeJp1Q4ODti8eTPWrFkDGxsb/P7779i9e7fEA1OCg4MxfPhwDBgwAI0bN0ZWVhYOHTpUZvmGQ4cOQU9PT+LVokWLYtsqKSnhxIkTqF27tlAvt+B25IJf3P39/bF48WKsWLEClpaW6NChA1JTU4U+wsPDERsbCwMDgwo9lAwAVq5ciS5dumDIkCEwNzdH//798eHDhwr1UdjEiRPh7OyMDh06wMPDA15eXsJDpcpLS0sLx44dQ1ZWFpydndGwYUOsXbu21Jqu0jZw4ED8/PPP6N69O5o2bYo///xTeIgPkH/ebt26BW9vb5iammLAgAEYOnSo8BAqb29vuLu7o1WrVtDW1saWLVuK7KNq1ao4cuQIatSogfbt28PKygpz5swpNUA9ZMgQHDlyBE+fPkXnzp1hbm6Ofv36QU1NTQh42dvbY/v27di6dSsaNGiAkJAQTJs2TeKBWd9KSUkJ48ePR8+ePeHo6AgVFRVs27atzO369OkDPT091KpVCz4+PrC0tMTBgwchJ/ftf9+KjIyEvr4+nJ2d8fPPP2PAgAGoUaPGN/cH5Ne6XbVqFRYuXAgbGxscOnQIo0aNqlDJFpFIhOrVq0vUnS6sY8eOGDVqFIYNGwZbW1ucPn1aeMBZARcXF+zYsQN79+6Fra0tWrdujfPnz3/XsZXlW79fvv6+kJGRQcuWLSESiUqt3+rg4IBBgwahe/fu0NbWLjFz+1uoqamVGPCWkZHB1q1bcfHiRTRo0ACjRo36pvreFhYWWLFiBZYvXw4bGxucP39e+AwWWL9+Pd6+fQt7e3v07t0bQUFB33SNFv5Oadq0KZKSkrBjx45SM4jL0r17d0yZMgXBwcFo2LAhHj16VOFa3ERERERERBUhEn9dmI2IiP4n9e/fH7du3cLJkycreyhE/xiZmZlQV1cHJgCQTgl5IqL/FPFU/jpJRET/Gwp+N3j37l2JiS8F/rElBYiI6MdasGAB2rZtC2VlZRw8eBAbNmyQSjkGIiIiIiIiov9lDLgSEf2POn/+PObNm4f379+jbt26WLp0Kfr161fZwyIiIiIiIiL6V2PAlYjof9T27dsrewhERERERERE/zn/2IdmEREREREREREREf3bMOBKREREREREREREJCUsKUBERERUhncTy34SKREREREREcAMVyIiIiIiIiIiIiKpYcCViIiIiIiIiIiISEoYcCUiIiIiIiIiIiKSEgZciYiIiIiIiIiIiKSEAVciIiIiIiIiIiIiKWHAlYiIiIiIiIiIiEhKGHAlIiIiIiIiIiIikhIGXImIiIiIiIiIiIikhAFXIiIiIiIiIiIiIilhwJWIiIiIiIiIiIhIShhwJSIiIiIiIiIiIpISBlyJiIiIiIiIiIiIpIQBVyIiIiIiIiIiIiIpYcCViIiIiIiIiIiISEoYcCUiIiIiIiIiIiKSEgZciYiIiIiIiIiIiKSEAVciIiIiIiIiIiIiKWHAlYiIiIiIiIiIiEhKGHAlIiIiIiIiIiIikhIGXImIiIiIiIiIiIikhAFXIiIiIiIiIiIiIilhwJWIiIiIiIiIiIhISuQqewBERERE/3Tqs9UBhcoeBRH924iniit7CERERFQJmOFKREREREREREREJCUMuBIRERERERERERFJCQOuRERERERERERERFLCgCsRERERERERERGRlDDgSkRERERERERERCQlDLgS/X8ikQi7d++u7GFUmKGhIRYvXlzZwyD6Ycr6bD58+BAikQjJycl/25ikZffu3ahXrx5kZWUxcuTIyh5OqUJDQ2Fra1vZw6gQFxeXf/y8EhERERHRfw8DrvQ/4fnz5xg+fDjq1q0LeXl5GBgYwNPTE3FxcUKb9PR0tGvX7m8fm4uLC0QiUYkvFxcXqe4vKipK6FtGRga1atVCnz598PLlS6nu598gNzcXc+bMgbm5ORQVFaGpqYmmTZti3bp1Uuk/KioKGhoaUunrW/df3DWloKAAIP/4HRwc8PPPP0ts9+7dOxgYGGDSpEnCsri4ODg4OEBVVRW6uroYP348vnz5IrFdSkoKnJycoKCgAAMDA8ybN6/EsV28eBEikQhnz54tdn2bNm2EcVXWZ/PvMHDgQHTp0gWPHz/G9OnTK3s4pRo7dqzEz8wfJSAgAF5eXkWWJyQkQCQSISMjo9x9xcTESMwr/0BFRERERER/B7nKHgDRj/bw4UM4OjpCQ0MD8+fPh5WVFXJycnD48GEMHToUt27dAgDo6upWyvhiYmLw+fNnAMDjx4/RpEkTHD16FJaWlgCAqlWrSn2fampquH37NvLy8nDlyhX06dMHz549w+HDh4u0zc3NFYKz/zVhYWFYvXo1li1bhkaNGiEzMxMXLlzA27dvK3toUlNwrgsTiUQAAFlZWURFRcHW1hbR0dHw9fUFAAwfPhyampqYOnUqAODKlSto3749Jk2ahI0bN+Lp06cYNGgQcnNzsWDBAgBAZmYmfvrpJ7i6umLVqlW4evUq+vbtCw0NDQwYMKDIuBo2bAgbGxtERESgWbNmEusePnyI+Ph4/PHHHwAq77P5o2VlZeHly5dwc3ODvr7+N/fz+fPnH/Jz4msqKipQUVH54fuRJk1NzcoeAhERERER/Q/670VQiL4yZMgQiEQinD9/Ht7e3jA1NYWlpSVGjx4tkV1X+Lblz58/Y9iwYdDT04OCggLq1KmD2bNnC20zMjIwcOBA6OjoQEFBAQ0aNMC+ffuE9Tt37oSlpSXk5eVhaGiI8PDwEsenqakJXV1d6OrqQltbGwCgpaUlLLtx4wacnJygqKgIAwMDBAUF4cOHDyX2l5GRgX79+kFbWxtqampo3bo1rly5ItFGJBJBV1cX+vr6aNeuHYKCgnD06FH89ddfQlbm3r17Ub9+fcjLyyMtLQ3Z2dkYO3YsatasCWVlZTRt2hQJCQlCn48ePYKnpyeqVasGZWVlWFpa4sCBA8L6a9euoV27dlBRUYGOjg569+6N169fC+tdXFwQFBSE4OBgYU5CQ0OLHFtp837q1KkKzdXevXsxZMgQdO3aFUZGRrCxsUFgYCDGjh0LANi4cSO0tLSQnZ0tsZ2Xlxd69+4NID8Y2apVK6iqqkJNTQ0NGzbEhQsXkJCQgD59+uDdu3dCZmnB8ZQ1lwXnYN++fTAzM4OSkhK6dOmCjx8/YsOGDTA0NES1atUQFBSE3NzcEo+v8Lku/NLR0RHWm5qaYs6cORg+fDjS09OxZ88ebN26FRs3bhSCeNu2bYO1tTVCQkJQr149ODs7Y968eVi+fDnev38PAIiOjsbnz58REREBS0tL9OjRA0FBQVi4cGGJYwsMDMS2bdvw8eNHieVRUVHQ09ODu7u7cAyFSwqcP38ednZ2UFBQQKNGjXD58uUifZd1vWVnZyMoKAg1atSAgoICWrRogaSkJIk+rl+/jg4dOkBNTQ2qqqpwcnLCvXv3AAB5eXmYNm0aatWqBXl5edja2uLQoUPCtgVlDmJiYtCqVSsoKSnBxsYGZ86cAZCframqqgoAaN26NUQikXANlHUdGxoaYvr06fDz84OampoQ0C7PdrNmzULfvn2hqqqK2rVrY82aNRLH/OTJE/j4+EBTUxPKyspo1KgRzp07B6BoSYGCTNQFCxZAT08PWlpaGDp0KHJycoQ26enp8PDwgKKiIoyMjLB582apZZkWjGfTpk0wNDSEuro6evToIVyTgGRJARcXFzx69AijRo0SPpNEREREREQ/AgOu9J/25s0bHDp0CEOHDoWysnKR9SXd7r106VLs3bsX27dvx+3btxEdHQ1DQ0MA+YGWdu3aITExEb/99htu3LiBOXPmQFZWFkD+rdLdunVDjx49cPXqVYSGhmLKlCmIioqq8Pjv3bsHd3d3eHt7IyUlBdu2bcOpU6cwbNiwErfp2rUrXr58iYMHD+LixYuwt7dHmzZt8ObNmxK3UVRURF5ennCL+MePHzF37lysW7cO169fR40aNTBs2DCcOXMGW7duRUpKCrp27Qp3d3ekpqYCAIYOHYrs7GycOHECV69exdy5c4VsuIyMDLRu3Rp2dna4cOECDh06hBcvXqBbt24S49iwYQOUlZVx7tw5zJs3D9OmTUNsbGy55v1b5kpXVxfHjh3Dq1evSpzL3Nxc7N27V1j28uVL7N+/H3379gUA+Pr6olatWkhKSsLFixcxYcIEVKlSBQ4ODli8eDHU1NSQnp6O9PR0IZBb1lwWnIOlS5di69atOHToEBISEtC5c2ccOHAABw4cwKZNm7B69Wr8/vvvJR5feQ0fPhw2Njbo3bs3BgwYgJCQENjY2Ajrs7OzhTIEBRQVFfHp0ydcvHgRAHDmzBm0bNlSItPSzc0Nt2/fLjFj2NfXF9nZ2RLHIBaLsWHDBgQEBAjntrCsrCx06NAB9evXx8WLFxEaGirMa4HyXG/BwcHYuXMnNmzYgEuXLqFevXpwc3MTPidPnz5Fy5YtIS8vj2PHjuHixYvo27ev8BlZsmQJwsPDsWDBAqSkpMDNzQ0dO3aUOIcAMGnSJIwdOxbJyckwNTWFj48Pvnz5AgcHByHzeOfOnUhPT4eDg0O5r+MFCxbAxsYGly9fxpQpU8q9XXh4uBCkHjJkCAYPHiyMIysrC87Oznj69Cn27t2LK1euIDg4GHl5ecWePwCIj4/HvXv3EB8fjw0bNiAqKkriZ52fnx+ePXuGhIQE7Ny5E2vWrJFq+ZJ79+5h9+7d2LdvH/bt24fjx49jzpw5xbaNiYlBrVq1MG3aNOEzWZzs7GxkZmZKvIiIiIiIiCqCJQXoP+3u3bsQi8UwNzev0HZpaWkwMTFBixYtIBKJUKdOHWHd0aNHcf78edy8eROmpqYAgLp16wrrFy5ciDZt2mDKlCkA8jMIb9y4gfnz5yMgIKBC45g9ezZ8fX2FDC0TExMsXboUzs7OWLlyZZEg2KlTp3D+/Hm8fPkS8vLyAPIDM7t378bvv/9e7K3dqampWLVqFRo1aiRk3OXk5GDFihVC0C0tLQ2RkZFIS0sTbn0eO3YsDh06hMjISMyaNQtpaWnw9vaGlZVVkTlZtmwZ7OzsMGvWLGFZREQEDAwMcOfOHWEera2thdvYTUxMsGzZMsTFxaFt27ZlzntF5wrIP1ddunSBrq4uLC0t4eDggE6dOgn1QhUVFdGzZ09ERkaia9euAIDffvsNtWvXFmrrpqWlYdy4ccI1ZmJiIvSvrq4uZJgWKM9cFpyDlStXwtjYGADQpUsXbNq0CS9evICKigrq16+PVq1aIT4+Ht27dy9ybAXevXtX5DZwJycnHDx4UHgvEomwcuVKWFhYwMrKChMmTJBo7+bmhsWLF2PLli3o1q0bnj9/jmnTpgGAELR6/vw5jIyMJLYryKR9/vw5qlWrVmRsmpqa6Ny5MyIiIuDn5wcgP4D38OFD9OnTp9jj2bx5M/Ly8rB+/XooKCjA0tIST548weDBg4U2ZV1vNWvWxMqVKxEVFSWc67Vr1yI2Nhbr16/HuHHjsHz5cqirq2Pr1q2oUqUKAAjXHZD/uRo/fjx69OgBAJg7dy7i4+OxePFiLF++XGg3duxYeHh4AMgvYWFpaYm7d+/C3NwcNWrUEOah4Bop73XcunVrjBkzRthPv379yrVd+/btMWTIEADA+PHjsWjRIsTHx8PMzAybN2/Gq1evkJSUJNyKX69evWLPQ4Fq1aph2bJlkJWVhbm5OTw8PBAXF4f+/fvj1q1bOHr0KJKSktCoUSMAwLp16yQ+I98rLy8PUVFRws+u3r17Iy4uDjNnzizSVlNTE7KyskId4pLMnj0bYWFhUhsjERERERH972GGK/2nicXib9ouICAAycnJMDMzQ1BQEI4cOSKsS05ORq1atSSCL4XdvHkTjo6OEsscHR2Rmppa5u3fX7ty5QqioqKE2okqKipwc3NDXl4eHjx4UGz7rKwsaGlpSWzz4MED4VZo4P+CcEpKSjAzM4OOjg6io6OF9VWrVoW1tbXw/urVq8jNzYWpqalEv8ePHxf6DQoKwowZM+Do6IipU6ciJSVFYlzx8fES2xYEKAuPq/A+AUBPT0/Ihitr3is6VwBQv359XLt2DWfPnkXfvn3x8uVLeHp6ol+/fkKb/v3748iRI3j69CmA/NvdAwIChNuRR48ejX79+sHV1RVz5syROJ7ilGcuAUBJSUkItgL5wUtDQ0OJ4KmOjk6Z2YKqqqpITk6WeBX3ULCIiAgoKSnhwYMHePLkicS6n376CfPnz8egQYMgLy8PU1NTtG/fHgC+u7Zv3759ceLECeHYIyIi4OzsXGKg7+bNm7C2tpYIoDdv3lyiTVnX271795CTkyPxOa1SpQqaNGmCmzdvAsi/3pycnIRga2GZmZl49uxZsZ/zgu0LFL6m9fT0AKDUc1be67gggFnR7QqPp+CPAYU/Y3Z2dhWqe2ppaSmRiVz4M3v79m3IycnB3t5eWF+vXr1ig+/fytDQUAi2fr3/bzVx4kS8e/dOeD1+/Ph7h0lERERERP9jmOFK/2kmJiYQiUTCg7HKy97eHg8ePMDBgwdx9OhRdOvWDa6urvj999+hqKj4g0ZbVFZWFgYOHIigoKAi62rXrl1sez09PYl6oAUKl09QVVXFpUuXICMjAz09vSLHpKioKFHfMCsrC7Kysrh48WKR27wLAoD9+vWDm5sb9u/fjyNHjmD27NkIDw/H8OHDkZWVBU9PT8ydO7fIuAqCUACKBLdEIpFwO3NZ817RuSogIyODxo0bo3Hjxhg5ciR+++039O7dG5MmTYKRkRHs7OxgY2ODjRs34qeffsL169exf/9+YfvQ0FD07NkT+/fvx8GDBzF16lRs3boVnTt3LnGcZc1lSXNR2vyUdnxlZSmePn0aixYtwpEjRzBjxgwEBgbi6NGjEtfA6NGjMWrUKKSnp6NatWp4+PAhJk6cKGQZ6+rq4sWLFxL9FrwvLZuwTZs2qF27NqKiojBu3DjExMRg9erVpY63LGVdb2UFxYGyr7fyKnzOCuaztHNW3uv46xIp5d3uez5jxfmWa7IsampqePToUZHlGRkZkJWVlTj2H7F/eXl54Q4BIiIiIiKib8GAK/2naWpqws3NDcuXL0dQUFCRIEVGRkaJdVzV1NTQvXt3dO/eHV26dIG7uzvevHkDa2trPHnyROJW+MIsLCyQmJgosSwxMRGmpqbF1qQsjb29PW7cuFFmwKxw++fPn0NOTk6oOVuc8gThCrOzs0Nubi5evnwJJyenEtsZGBhg0KBBGDRoECZOnIi1a9di+PDhsLe3x86dO2FoaAg5uW/7sVPWvFd0rkpSv359AJB42FC/fv2wePFiPH36FK6urjAwMJDYxtTUFKamphg1ahR8fHwQGRmJzp07o2rVqkWymss7l3+Xjx8/IiAgAIMHD0arVq1gZGQEKysrrFq1SuI2fSA/mFVQBmHLli0wMDAQshebN2+OSZMmIScnRwiCxcbGwszMrNSMRhkZGfTp0wfr169HzZo1UbVqVXTp0qXE9hYWFti0aRM+ffokZLkWfvgdgDKvN2NjY1StWhWJiYlCuZCcnBwkJSUJt+RbW1tjw4YNEsdTQE1NDfr6+khMTISzs7OwPDExEU2aNClx7OXxrdexNK5/a2trrFu3Dm/evKlQlmtJzMzM8OXLF1y+fBkNGzYEkF/mpaSavoW327p1K7KzsyUCn5cuXYKRkVGxWcflVdxnkoiIiIiISNpYUoD+85YvX47c3Fw0adIEO3fuRGpqKm7evImlS5cWuRW5wMKFC7FlyxbcunULd+7cwY4dO6CrqwsNDQ04OzujZcuW8Pb2RmxsrJAJW/CE8jFjxiAuLg7Tp0/HnTt3sGHDBixbtqzIg33KY/z48Th9+jSGDRuG5ORkpKamYs+ePSU+CMrV1RXNmzeHl5cXjhw5gocPH+L06dOYNGkSLly4UOH9FzA1NYWvry/8/PwQExODBw8e4Pz585g9e7aQ7Tly5EgcPnwYDx48wKVLlxAfHw8LCwsA+Q/UevPmDXx8fJCUlIR79+7h8OHD6NOnT7mDH2XNe0XnCsivi7po0SKcO3cOjx49QkJCAoYOHQpTU1OJur89e/bEkydPsHbtWuFhWQDw119/YdiwYUhISMCjR4+QmJiIpKQk4bgNDQ2RlZWFuLg4vH79Gh8/fizXXEqTWCzG8+fPi7wKsgAnTpwIsVgsPGjI0NAQCxYsQHBwMB4+fCj0M3/+fFy9ehXXr1/H9OnTMWfOHCxdulT4I0LPnj1RtWpVBAYG4vr169i2bRuWLFmC0aNHlznGPn364OnTp/jll1/g4+NTaqZlz549IRKJ0L9/f9y4cQMHDhzAggULJNqUdb0pKytj8ODBGDduHA4dOoQbN26gf//++PjxIwIDAwHkP9gsMzMTPXr0wIULF5CamopNmzYJD5gaN24c5s6di23btuH27duYMGECkpOTMWLEiPKfnGJ8y3X8PdsV5uPjA11dXXh5eSExMRH379/Hzp07cebMmW86FnNzc7i6umLAgAE4f/48Ll++jAEDBhTJoP+ar68vRCIR/Pz8cPHiRdy9excRERFYvHixRN3ab2FoaIgTJ07g6dOneP369Xf1RUREREREVBIGXOk/r27durh06RJatWqFMWPGoEGDBmjbti3i4uKwcuXKYrdRVVXFvHnz0KhRIzRu3BgPHz7EgQMHhHqVO3fuROPGjeHj44P69esjODhYCBza29tj+/bt2Lp1Kxo0aICQkBBMmzatwg/MAvIzzo4fP447d+7AyckJdnZ2CAkJEbIMvyYSiXDgwAG0bNkSffr0gampKXr06IFHjx4JDzD6VpGRkfDz88OYMWNgZmYGLy8vJCUlCbcr5+bmYujQobCwsIC7uztMTU2xYsUKABCyAXNzc/HTTz/BysoKI0eOhIaGRoVqgJY27xWdKyD/YVB//PEHPD09YWpqCn9/f5ibm+PIkSMSmZHq6urw9vaGiooKvLy8hOWysrL4888/4efnB1NTU3Tr1g3t2rUTHrjj4OCAQYMGoXv37tDW1sa8efPKNZfSlJmZCT09vSKvly9f4vjx41i+fDkiIyOhpKQkbDNw4EA4ODggMDBQqIN88OBBODk5oVGjRti/fz/27NkjMRfq6uo4cuQIHjx4gIYNG2LMmDEICQkp9kFtX6tduzZcXV3x9u1biYB2cVRUVPDHH3/g6tWrsLOzw6RJk4qUDijP9TZnzhx4e3ujd+/esLe3x927d3H48GEhG1dLSwvHjh1DVlYWnJ2d0bBhQ6xdu1bIrgwKCsLo0aMxZswYWFlZ4dChQ9i7d+93PxDqW67j79musKpVq+LIkSOoUaMG2rdvDysrK8yZM6fCmfmFbdy4ETo6OmjZsiU6d+6M/v37Q1VVtdiH2BXQ0NDAyZMnkZOTg44dO8LW1hZLly7FwoULMXDgwG8eCwBMmzYNDx8+hLGxMbS1tb+rLyIiIiIiopKIxN/6VCEiov8hbdq0gaWlJZYuXVrZQyH613ry5AkMDAxw9OhRtGnTprKHUy6ZmZlQV1cHJgAoOU5MRFQs8VT+qkVERPRfUfC7wbt376CmplZqW9ZwJSIqxdu3b5GQkICEhAQhY5eIyqcgS9jKygrp6ekIDg6GoaEhWrZsWdlDIyIiIiIi+mEYcCUiKoWdnR3evn2LuXPnwszMrLKHQ/SvkpOTg19++QX379+HqqoqHBwcEB0d/V0PviIiIiIiIvqnY0kBIiIiohKwpAARfQ+WFCAiIvrvqEhJAT40i4iIiIiIiIiIiEhKGHAlIiIiIiIiIiIikhLWcCUiIiIqw7uJZd82REREREREBDDDlYiIiIiIiIiIiEhqGHAlIiIiIiIiIiIikhIGXImIiIiIiIiIiIikhAFXIiIiIiIiIiIiIilhwJWIiIiIiIiIiIhIShhwJSIiIiIiIiIiIpISBlyJiIiIiIiIiIiIpIQBVyIiIiIiIiIiIiIpYcCViIiIiIiIiIiISEoYcCUiIiIiIiIiIiKSEgZciYiIiIiIiIiIiKSEAVciIiIiIiIiIiIiKWHAlYiIiIiIiIiIiEhKGHAlIiIiIiIiIiIikhIGXImIiIiIiIiIiIikhAFXIiIiIiIiIiIiIilhwJWIiIiIiIiIiIhIShhwJSIiIiIiIiIiIpISBlyJiIiIiIiIiIiIpIQBVyIiIiIiIiIiIiIpYcCViIiIiIiIiIiISEoYcCUiIiIiIiIiIiKSErnKHgARERHRP536bHVAobJHQUT/FOKp4soeAhEREf2DMcOViIiIiIiIiIiISEoYcCUiIiIiIiIiIiKSEgZciYiIiIiIiIiIiKSEAVciIiIiIiIiIiIiKWHAlYiIiIiIiIiIiEhKGHAlIiIiIiIiIiIikhIGXImI/qWioqKgoaFR2cOosNDQUNja2kq934SEBIhEImRkZHxXP4aGhli8eLFUxlRALBZjwIAB0NTUhEgkQnJyslT7L48fNe/SIhKJsHv37h/S99fn9Efui4iIiIiIiAFXIqqwgIAAeHl5FVleXMArNzcXixYtgpWVFRQUFFCtWjW0a9cOiYmJEttGRUVBJBLB3d1dYnlGRgZEIhESEhJKHE9oaChEIpHEy9zcvNi2YrEY7dq1KzbgkpaWBg8PDygpKaFGjRoYN24cvnz5UuQY7e3tIS8vj3r16iEqKqrEcRVYu3YtbGxsoKKiAg0NDdjZ2WH27NllbleW7t27486dO9/dT3FcXFyKzGnhl4uLyw/Zb2kuX76Mrl27QkdHBwoKCjAxMUH//v2lPgdJSUkYMGCAVPs8dOgQoqKisG/fPqSnp6NBgwZS7b/wuZGTk0Pt2rUxevRoZGdnC23Gjh2LuLg4qe7371LatSgSiRAaGlrZQyQiIiIiIhLIVfYAiOi/SywWo0ePHjh69Cjmz5+PNm3aIDMzE8uXL4eLiwt27NghEbiVk5PD0aNHER8fj1atWlVoX5aWljh69KhEX8VZvHgxRCJRkeW5ubnw8PCArq4uTp8+jfT0dPj5+aFKlSqYNWsWAODBgwfw8PDAoEGDEB0djbi4OPTr1w96enpwc3Mrdn8REREYOXIkli5dCmdnZ2RnZyMlJQXXrl2r0PF9LScnB4qKilBUVPyufkoSExODz58/AwAeP36MJk2a4OjRo7C0tAQAVK1a9YfstyT79u2Dt7c33NzcEB0dDWNjY7x8+RI7duzAlClTsG3bNqntS1tbu9T1OTk5qFKlSoX6vHfvHvT09ODg4PDN4xKLxcjNzS3x2o6MjIS7uztycnJw5coV9OnTB8rKypg+fToAQEVFBSoqKt+8/8qUnp4u/Hvbtm0ICQnB7du3hWX/1uMiIiIiIqL/Jma4EtEPs337dvz+++/YuHEj+vXrByMjI9jY2GDNmjXo2LEj+vXrhw8fPgjtlZWV0bdvX0yYMKHC+5KTk4Ourq7wql69epE2ycnJCA8PR0RERJF1R44cwY0bN/Dbb7/B1tYW7dq1w/Tp07F8+XIh8Lhq1SoYGRkhPDwcFhYWGDZsGLp06YJFixaVOK69e/eiW7duCAwMRL169WBpaQkfHx/MnDlTot26detgYWEBBQUFmJubY8WKFcK6hw8fQiQSYdu2bXB2doaCggKio6OLLSmwZ88e2NvbQ0FBAXXr1kVYWJiQpSsWixEaGoratWtDXl4e+vr6CAoKKnbcmpqawlwWBCC1tLSE9+PGjYORkREUFRVhZmaGJUuWSGyfkJCAJk2aQFlZGRoaGnB0dMSjR4+K3de9e/dQt25dDBs2DGKxuMj6jx8/ok+fPmjfvj327t0LV1dXGBkZoWnTpliwYAFWr14t0f7ixYto1KgRlJSU4ODgIBGYu3fvHjp16gQdHR2oqKigcePGEoF6oPjbz1euXImOHTtCWVkZM2fOxNu3b+Hr6wttbW0oKirCxMQEkZGRxR5fQEAAhg8fjrS0NIhEIhgaGgIAsrOzERQUhBo1akBBQQEtWrRAUlKSxByKRCIcPHgQDRs2hLy8PE6dOlXsPgBAQ0MDurq6MDAwQIcOHdCpUydcunRJWP91SYEvX74gKCgIGhoa0NLSwvjx4+Hv719s9nqBP//8Ez4+PqhZsyaUlJRgZWWFLVu2SLRxcXFBUFAQgoODhevo6wzU1NRUtGzZEgoKCqhfvz5iY2NL3CcAic+2uro6RCKR8P7Dhw/w9fUt9ZxWRHZ2NjIzMyVeREREREREFcGAKxH9MJs3b4apqSk8PT2LrBszZgz+/PPPIoGW0NBQXL16Fb///nuF9pWamgp9fX3UrVsXvr6+SEtLk1j/8eNH9OzZE8uXL4eurm6R7c+cOQMrKyvo6OgIy9zc3JCZmYnr168LbVxdXSW2c3Nzw5kzZ0ocl66uLs6ePVtisBEAoqOjERISgpkzZ+LmzZuYNWsWpkyZgg0bNki0mzBhAkaMGIGbN28Wm1F78uRJ+Pn5YcSIEbhx4wZWr16NqKgoIbi7c+dOLFq0CKtXr0Zqaip2794NKyurEsdVkry8PNSqVQs7duzAjRs3EBISgl9++QXbt28HkB/I8/LygrOzM1JSUnDmzBkMGDCg2MzilJQUtGjRAj179sSyZcuKbXP48GG8fv0awcHBxY7n66DzpEmTEB4ejgsXLkBOTg59+/YV1mVlZaF9+/aIi4vD5cuX4e7uDk9PzyLXy9dCQ0PRuXNnXL16FX379sWUKVNw48YNHDx4EDdv3sTKlSuLDfIDwJIlSzBt2jTUqlUL6enpQlA1ODgYO3fuxIYNG3Dp0iXUq1cPbm5uePPmjcT2EyZMwJw5c3Dz5k1YW1uXOs4Cd+7cwbFjx9C0adMS28ydOxfR0dGIjIxEYmIiMjMzy6xr+unTJzRs2BD79+/HtWvXMGDAAPTu3Rvnz5+XaLdhwwYoKyvj3LlzmDdvHqZNmyZ81vPy8vDzzz+jatWqOHfuHFatWoXx48eX67iK863ntCSzZ8+Gurq68DIwMPjmsRERERER0f8mlhQgom+yb9++Irfx5ubmSry/c+cOLCwsit2+YPnX9Tf19fUxYsQITJo0qdRMu8KaNm2KqKgomJmZIT09HWFhYXBycsK1a9egqqoKABg1ahQcHBzQqVOnYvt4/vy5RLAVgPD++fPnpbbJzMzEX3/9Vezt/VOnTsXPP/8MQ0NDmJqaonnz5mjfvj26dOkCGRkZoU14eDh+/vlnAICRkZEQMPX39xf6GjlypNCmOGFhYZgwYYKwTd26dTF9+nQEBwdj6tSpSEtLg66uLlxdXVGlShXUrl0bTZo0KXliS1ClShWEhYUJ742MjHDmzBls374d3bp1Q2ZmJt69e4cOHTrA2NgYAIq9Dk6fPo0OHTpg0qRJGDNmTIn7S01NBYAS6/J+bebMmXB2dgaQH6z08PDAp0+foKCgABsbG9jY2Ahtp0+fjl27dmHv3r0YNmxYiX327NkTffr0Ed6npaXBzs4OjRo1AgAha7U46urqUFVVhaysrBDs//DhA1auXImoqCi0a9cOQH6t39jYWKxfvx7jxo0Ttp82bRratm1b5nH7+PhAVlYWX758QXZ2Njp06ICJEyeW2P7XX3/FxIkT0blzZwDAsmXLcODAgVL3UbNmTYwdO1Z4P3z4cBw+fBjbt2+XuJasra0xdepUAICJiQmWLVuGuLg4tG3bFkePHsWtW7dw+PBh6OvrAwBmzZolzENFfes5LcnEiRMxevRo4X1mZiaDrkREREREVCHMcCWib9KqVSskJydLvNatW1ekXXG3iJdl/PjxePXqVbG3/henXbt26Nq1K6ytreHm5oYDBw4gIyNDyLjcu3cvjh07JvUnz5eHnp4ezpw5g6tXr2LEiBH48uUL/P394e7ujry8PHz48AH37t1DYGCgUGNTRUUFM2bMwL179yT6KgjuleTKlSuYNm2aRD/9+/dHeno6Pn78iK5du+Kvv/5C3bp10b9/f+zatavIQ8HKa/ny5WjYsCG0tbWhoqKCNWvWCBmFmpqaCAgIgJubGzw9PbFkyRKJGpxAfsCybdu2CAkJKTXYClT8GiqcBaqnpwcAePnyJYD8bMixY8fCwsICGhoaUFFRwc2bN8vMhvx67gcPHoytW7fC1tYWwcHBOH36dIXGeO/ePeTk5MDR0VFYVqVKFTRp0gQ3b94sdd8lWbRoEZKTk3HlyhXs27cPd+7cQe/evYtt++7dO7x48UIiSCorK4uGDRuWuo/c3FxMnz4dVlZW0NTUhIqKCg4fPlxk/r7OxNXT0xPOwc2bN2FgYCAEWwGgefPm5TrG4nzrOS2JvLw81NTUJF5EREREREQVwYArEX0TZWVl1KtXT+JVs2ZNiTampqZFgkcFCpabmpoWWaehoYGJEyciLCwMHz9+rPDYNDQ0YGpqirt37wIAjh07hnv37kFDQwNycnLCQ4e8vb3h4uICIP/W/xcvXkj0U/C+ICuxpDZqamplPryqQYMGGDJkCH777TfExsYiNjYWx48fR1ZWFoD87MbCwetr167h7NmzEn0oKyuXuo+srCyEhYVJ9HP16lWkpqZCQUEBBgYGuH37NlasWAFFRUUMGTIELVu2RE5OTqn9fm3r1q0YO3YsAgMDceTIESQnJ6NPnz5CrVsg/wFOZ86cgYODA7Zt2wZTU1OJ49HW1kaTJk2wZcuWMmtkFlwjt27dKtf4Cj/QqqBEQV5eHgBg7Nix2LVrF2bNmoWTJ08iOTkZVlZWEmMvztdz365dOzx69AijRo3Cs2fP0KZNG4nMT2kq67wX0NXVRb169WBmZgYPDw+EhYVh27ZtwudAGubPn48lS5Zg/PjxiI+PR3JyMtzc3IrM39cPFROJRMI5kLZvPadEREREREQ/CgOuRPTD9OjRA6mpqfjjjz+KrAsPD4eWllaJt0oPHz4cMjIyRR7GVB5ZWVnCU+GB/NvKU1JSJAKRQH5GYMGDjpo3b46rV68KWXgAEBsbCzU1NdSvX19oExcXJ7Gv2NjYCmfnFfT34cMH6OjoQF9fH/fv3y8SwDYyMqpQv/b29rh9+3aRfurVqyeUL1BUVISnpyeWLl2KhIQEIfu2IhITE+Hg4IAhQ4bAzs4O9erVK5KNCwB2dnaYOHEiTp8+jQYNGmDz5s3COkVFRezbtw8KCgpwc3PD+/fvS9zfTz/9hOrVq2PevHnFrs/IyKjQ2AMCAtC5c2dYWVlBV1cXDx8+LPf2hWlra8Pf3x+//fYbFi9ejDVr1pR7W2NjY1StWhWJiYnCspycHCQlJQnXx/eSlZUFAPz1119F1qmrq0NHR0fiIV25ubkSD9kqTmJiIjp16oRevXrBxsYGdevWLVIWpCwWFhZ4/PixRNbz139cqAhpnlMiIiIiIiJpYA1XIvphevTogR07dsDf3x/z589HmzZtkJmZieXLl2Pv3r3YsWNHidl7CgoKCAsLw9ChQ8vcz9ixY+Hp6Yk6derg2bNnmDp1KmRlZeHj4wPg/55w/rXatWsLQc2ffvoJ9evXR+/evTFv3jw8f/4ckydPxtChQyEvLw8AGDRoEJYtW4bg4GD07dsXx44dw/bt27F///4SxzZ48GDo6+ujdevWwkOTZsyYAW1tbSFQGxYWhqCgIKirq8Pd3R3Z2dm4cOEC3r59K1FLsiwhISHo0KEDateuLdSIvXLlCq5du4YZM2YgKioKubm5aNq0KZSUlPDbb79BUVERderUKfc+gPyanBs3bsThw4dhZGSETZs2ISkpSZjLBw8eYM2aNejYsSP09fVx+/ZtpKamws/PT6IfZWVl7N+/H+3atUO7du1w6NChInWBC9qtW7cOXbt2RceOHREUFIR69erh9evX2L59O9LS0rB169Zyjz0mJgaenp4QiUSYMmXKN2VehoSEoGHDhrC0tER2djb27dtXYr3i4igrK2Pw4MEYN24cNDU1Ubt2bcybNw8fP35EYGBghccD5Aeenz9/jry8PKSmpmLatGkwNTUtcVzDhw/H7NmzUa9ePZibm+PXX3/F27dvi31wWQETExP8/vvvOH36NKpVq4aFCxfixYsXFQoSu7q6wtTUVPi5kJmZiUmTJlX4eAuPSRrnlIiIiIiISFqY4UpEP4xIJML27dvxyy+/YNGiRTAzM4OTkxMePXqEhISEMh+K5e/vj7p165a5nydPnsDHxwdmZmbo1q0btLS0cPbsWWhra5d7rLKysti3bx9kZWXRvHlz9OrVC35+fpg2bZrQxsjICPv370dsbCxsbGwQHh6OdevWwc3NrcR+XV1dcfbsWXTt2hWmpqbw9vaGgoIC4uLioKWlBQDo168f1q1bh8jISFhZWcHZ2RlRUVEVznB1c3PDvn37cOTIETRu3BjNmjXDokWLhICqhoYG1q5dC0dHR1hbW+Po0aP4448/hHGU18CBA/Hzzz+je/fuaNq0Kf78808MGTJEWK+kpIRbt27B29sbpqamGDBgAIYOHYqBAwcW6UtFRQUHDx6EWCyGh4cHPnz4UOw+O3XqhNOnT6NKlSro2bMnzM3N4ePjg3fv3mHGjBnlHvvChQtRrVo1ODg4wNPTE25ubrC3t6/Q8QNA1apVMXHiRFhbW6Nly5aQlZUtd9C3wJw5c+Dt7Y3evXvD3t4ed+/exeHDh1GtWrUKjwcA+vTpAz09PdSqVQs+Pj6wtLTEwYMHhRIaXxs/fjx8fHzg5+eH5s2bQ0VFBW5ublBQUChxH5MnT4a9vT3c3Nzg4uICXV3dcj/croCMjAx27dqFv/76C02aNEG/fv0wc+bMCvVRmLTOKRERERERkbSIxN/yRBsiIiL6T8nLy4OFhQW6deuG6dOnV/Zw/jEyMzOhrq4OTABQciyaiP7HiKfyVygiIqL/NQW/G7x7967Mh+uypAAREdH/oEePHuHIkSNwdnZGdnY2li1bhgcPHqBnz56VPTQiIiIiIqJ/NZYUICIi+h8kIyODqKgoNG7cGI6Ojrh69SqOHj1aoVq0REREREREVBQzXImIiP4HGRgYIDExsbKHQURERERE9J/DDFciIiIiIiIiIiIiKWGGKxEREVEZ3k0suzA+ERERERERwAxXIiIiIiIiIiIiIqlhwJWIiIiIiIiIiIhIShhwJSIiIiIiIiIiIpISBlyJiIiIiIiIiIiIpIQBVyIiIiIiIiIiIiIpYcCViIiIiIiIiIiISEoYcCUiIiIiIiIiIiKSEgZciYiIiIiIiIiIiKSEAVciIiIiIiIiIiIiKfmmgGtGRgbWrVuHiRMn4s2bNwCAS5cu4enTp1IdHBEREREREREREdG/iVxFN0hJSYGrqyvU1dXx8OFD9O/fH5qamoiJiUFaWho2btz4I8ZJRERERERERERE9I9X4QzX0aNHIyAgAKmpqVBQUBCWt2/fHidOnJDq4IiIiIiIiIiIiIj+TSoccE1KSsLAgQOLLK9ZsyaeP38ulUERERERERERERER/RtVOOAqLy+PzMzMIsvv3LkDbW1tqQyKiIiIiIiIiIiI6N+owgHXjh07Ytq0acjJyQEAiEQipKWlYfz48fD29pb6AImIiIiIiIiIiIj+LSoccA0PD0dWVhZq1KiBv/76C87OzqhXrx5UVVUxc+bMHzFGIiIiIiIiIiIion8FuYpuoK6ujtjYWJw6dQopKSnIysqCvb09XF1df8T4iIiIiIiIiIiIiP41RGKxWFzZgyAiIiL6J8rMzIS6ujrevXsHNTW1yh4OERERERFVkor8blDhDFcASEpKQnx8PF6+fIm8vDyJdQsXLvyWLomIiIiIiIiIiIj+9SoccJ01axYmT54MMzMz6OjoQCQSCesK/5uIiIiIiIiIiIjof02FA65LlixBREQEAgICfsBwiIiIiIiIiIiIiP69ZCq8gYwMHB0df8RYiIiIiIiIiIiIiP7VKpzhOmrUKCxfvhyLFy/+AcMhIiIi+udRn60OKFT2KIiovMRT+VxgIiIiqjwVDriOHTsWHh4eMDY2Rv369VGlShWJ9TExMVIbHBEREREREREREdG/SYUDrkFBQYiPj0erVq2gpaXFB2URERERERERERER/X8VDrhu2LABO3fuhIeHx48YDxEREREREREREdG/VoUfmqWpqQljY+MfMRYiIiIiIiIiIiKif7UKB1xDQ0MxdepUfPz48UeMh4iIiIiIiIiIiOhfq8IlBZYuXYp79+5BR0cHhoaGRR6adenSJakNjoiIiIiIiIiIiOjfpMIBVy8vrx8wDCKi/4aEhAS0atUKb9++hYaGxjf3ExAQgIyMDOzevVtqY/s3cXFxga2tLRYvXvy37zs0NBS7d+9GcnLyD92PSCTCrl27vut7NSoqCiNHjkRGRgaAv2/sREREREREVLIKlxSYOnVqqS8i+m94/vw5RowYgXr16kFBQQE6OjpwdHTEypUrJUqKGBoaQiQSQSQSQVZWFvr6+ggMDMTbt28l+svMzMSkSZNgbm4OBQUF6OrqwtXVFTExMRCLxcWOISoqSqLvatWqoWnTppg2bRrevXv3Q4+/OC4uLsJ4RCIRdHR00LVrVzx69Eho4+DggPT0dKirq/+wcQQEBEiM4+uXoaGhMN6RI0eW2E/Hjh1Ru3ZtKCgoQE9PD71798azZ88k2qSkpMDJyQkKCgowMDDAvHnzivSzY8cO4bxaWVnhwIEDpY6/8Hkt/FJQUKjwXJRXWXNR2NixYxEXF/fN+woNDZU4LnV1dTg5OeH48eMS7dLT09GuXbtv3k9xvnfs5fXx40dMnDgRxsbGUFBQgLa2NpydnbFnzx6p9B8aGgpbW1up9EVERERERPR3q3DAlYj+++7fvw87OzscOXIEs2bNwuXLl3HmzBkEBwdj3759OHr0qET7adOmIT09HWlpaYiOjsaJEycQFBQkrM/IyICDgwM2btyIiRMn4tKlSzhx4gS6d++O4ODgUoOnampqSE9Px5MnT3D69GkMGDAAGzduhK2tbZHg4N+hf//+SE9Px7Nnz7Bnzx48fvwYvXr1EtZXrVoVurq6EIlEP2wMS5YsQXp6uvACgMjISOF9UlJSufpp1aoVtm/fjtu3b2Pnzp24d+8eunTpIqzPzMzETz/9hDp16uDixYuYP38+QkNDsWbNGqHN6dOn4ePjg8DAQFy+fBleXl7w8vLCtWvXSt13wXkt/CocuK4MYrEYX758gYqKCrS0tL6rL0tLS+G4zpw5AxMTE3To0EHiWtfV1YW8vPz3DluCNMZeHoMGDUJMTAx+/fVX3Lp1C4cOHUKXLl3w559//vB9ExERERER/dNVOOCam5uLBQsWoEmTJtDV1YWmpqbEi4j+/YYMGQI5OTlcuHAB3bp1g4WFBerWrYtOnTph//798PT0lGivqqoKXV1d1KxZE61atYK/v79EPedffvkFDx8+xLlz5+Dv74/69evD1NQU/fv3R3JyMlRUVEoci0gkgq6uLvT09GBhYYHAwECcPn0aWVlZCA4OFtplZ2cjKCgINWrUgIKCAlq0aFEk8Hj9+nV06NABampqUFVVhZOTE+7duweg+AxILy8vBAQESCxTUlISxtOsWTMMGzZM4lgTEhIgEomEW7yjoqKgoaGBw4cPw8LCAioqKnB3dxcCpUD+z9XRo0dDQ0MDWlpaCA4OLjHrFwDU1dWhq6srvABAQ0NDeK+trV3itoWNGjUKzZo1Q506deDg4IAJEybg7NmzyMnJAQBER0fj8+fPiIiIgKWlJXr06IGgoCAsXLhQ6GPJkiVwd3fHuHHjYGFhgenTp8Pe3h7Lli0rdd8F57XwS0dHp8T22dnZGDt2LGrWrAllZWU0bdoUCQkJEm0SExPh4uICJSUlVKtWDW5ubnj79i0CAgJw/PhxLFmyRMg6ffjwoXCuDh48iIYNG0JeXh6nTp0qNruyYA7k5eWhp6eHYcOGlXp8cnJywnHVr18f06ZNQ1ZWFu7cuSMxBwUlIx4+fAiRSISYmBi0atUKSkpKsLGxwZkzZyT6jYqKQu3ataGkpITOnTsXCXB+PfaAgAB4eXlhwYIF0NPTg5aWFoYOHSqcYyA/09bDwwOKioowMjLC5s2bYWhoWGo5h7179+KXX35B+/btYWhoiIYNG2L48OHo27cvgPw/wjRo0KDIdv+PvTuPqzH9/wf+OpX2RVpURGmPSoQpQjSKNBiyRWUJYxtLluzZsmUbY6di7DTGLqKGhCwVSpKlGcquJNL2+6Nf99fRnmOM+byej8d5fJz7vu7rvu7lnPn0Pu/7fTVt2hQzZ84EUPxZadmyJZSUlFC7dm20bt0aDx8+REhICAICAhAfHy9cr5CQEADFP94MHToUWlpaUFVVRYcOHRAfH1/q+Ldu3YoGDRpAWVkZI0eOREFBAZYsWQIdHR1oa2tjwYIF5V88IiIiIiKiz1TtgGtAQACWL1+OPn36IDMzExMmTMCPP/4IKSkpzJkz5wsMkYj+SS9evEB4eDhGjRoFJSWlMttUlL356NEjHD58GK1atQIAFBYWYvfu3fD09ISenl6p9srKypCRqV45aW1tbXh6euLQoUMoKCgAAEyePBkHDhxAaGgorl27BmNjY7i4uODly5fCuNq2bQs5OTmcOXMGV69exeDBg5Gfn1+tfX/s5cuX2Lt3r3Cs5cnJycGyZcuwfft2/Pnnn0hLS4Ofn5+wPigoCCEhIdi6dSvOnz+Ply9f4vfff6/xuGri5cuX2LFjBxwcHITJEGNiYtC2bVvIysoK7VxcXJCcnCyUjIiJiYGzs7NYXy4uLqUChZ9r9OjRiImJwe7du5GQkAAPDw+4uroiJSUFABAXF4eOHTvC0tISMTExOH/+PNzd3VFQUIBVq1bB3t5eyE5OT0+Hvr6+0PfUqVOxaNEiJCUlwdrautS+161bh1GjRmHYsGG4ceMGDh06BGNj4yqPPTc3F8HBwahduzbMzMwqbDt9+nT4+fkhLi4Opqam6Nevn3CPXrp0CUOGDMHo0aMRFxcHJycnzJ8/v9L9nz17FqmpqTh79ixCQ0MREhIiBDABwMvLC48fP0ZkZCQOHDiAjRs34unTpxX2qaOjg2PHjuHNmzdlrh88eDCSkpLEfvS4fv06EhISMGjQIOTn56N79+5o164dEhISEBMTg2HDhkEkEqFPnz6YOHGiWJZwnz59AAAeHh54+vQpjh8/jqtXr6JZs2bo2LGj8DkHgNTUVBw/fhwnTpzArl27sGXLFri5ueHvv/9GVFQUFi9ejBkzZuDSpUtljj03NxdZWVliLyIiIiIiouqo9qRZO3bswKZNm+Dm5oY5c+agX79+MDIygrW1NS5evCj2GDERfXvu3r2LoqKiUoEhTU1NvH//HgAwatQoLF68WFg3ZcoUzJgxAwUFBXj//j1atWolZEE+f/4cr169grm5uUTHaW5ujjdv3uDFixdQUlLCunXrEBISItTE3LRpE06dOoUtW7Zg0qRJ+PXXX6Gmpobdu3cLAUVTU9Nq73ft2rXYvHkzioqKkJOTA1NTU5w8ebLCbfLy8rB+/XoYGRkBKA4ezp07V1i/cuVK+Pv748cffwQArF+/vtI+JWXKlClYs2YNcnJy8N133+HIkSPCuoyMDBgaGoq1L8lCzcjIgLq6OjIyMkplptatWxcZGRkV7jczM7NUZrOjoyOOHz9eqm1aWhqCg4ORlpYmBO39/Pxw4sQJBAcHY+HChViyZAns7Oywdu1aYbvGjRsL/5aVlRWykz81d+5cfP/99+WOdf78+Zg4cSJ+/vlnYVmLFi0qPL4bN24Ix5eTkwMVFRXs2bMHqqqqFW7n5+cHNzc3AMU/cDZu3Bh3796Fubm5kE1cktltamqKCxcu4MSJExX2qa6ujjVr1kBaWhrm5uZwc3NDREQEfH19cfv2bZw+fRqxsbGws7MDAGzevBkmJiYV9rlx40Z4enpCQ0MDNjY2aNOmDXr16oXWrVsDAOrXrw8XFxcEBwcL5yo4OBjt2rVDo0aN8PLlS2RmZqJr167C58LCwkLov+SHmI+v1/nz53H58mU8ffpUKMWwbNkyHDx4EPv378ewYcMAFP/Is3XrVqioqMDS0hJOTk5ITk7GsWPHICUlBTMzMyxevBhnz54t88eSwMBABAQEVHj8REREREREFal2hmtGRgasrKwAFP9BVFKPrmvXrjh69KhkR0dE/xqXL19GXFwcGjdujNzcXLF1kyZNQlxcHBISEoQJe9zc3FBQUFDho/Gfo6RfkUiE1NRU5OXlCcEeAKhVqxZatmyJpKQkAMUZkI6OjkKwtaY8PT0RFxeH+Ph4nD9/HsbGxujUqVO5mX5AcRmCkqASAOjq6goZhJmZmUhPTxcL/MjIyAjBry9t0qRJuH79OsLDwyEtLQ0vL68vds0+pqKigri4OLHX5s2by2x748YNFBQUwNTUFMrKysIrKipKKAlRkuFaExWd66dPn+Lx48fV7tvMzEw4rqtXr+Knn36Ch4cHrly5UuF2H2fY6urqCmMAgKSkpFIBQnt7+0rH0rhxY0hLS4v1W9JncnIyZGRk0KxZM2G9sbEx1NXVK+yzbdu2uHfvHiIiItCrVy/cunULjo6OmDdvntDG19cXu3btwvv37/Hhwwfs3LlTKDlQp04d+Pj4wMXFBe7u7kJd4orEx8cjOzsbGhoaYvfB/fv3hfsAKJ7IT0VFRXhft25dWFpaQkpKSmxZeVm8/v7+yMzMFF5//fVXheMiIiIiIiL6VLUzXOvXr4/09HQ0aNAARkZGCA8PR7NmzRAbGyvxyT+I6J9nbGwMkUiE5ORkseWNGjUCACgoKJTaRlNTU3jE2sTEBCtXroS9vT3Onj2LDh06oHbt2rh9+7ZEx5mUlARVVVVoaGhUGqgpb9wfk5KSKhVo/LjOZQk1NTXhWI2NjbFlyxbo6upiz549GDp0aJl9fxrkFYlE/0hQsyo0NTWhqakJU1NTWFhYQF9fHxcvXoS9vT10dHTw5MkTsfYl70syD8trU1Ym6cekpKSq/Fh+dnY2pKWlcfXqVbHAIQAhi7Sy61uR8kpnfE6/srKyYsdna2uLgwcPYuXKlfjtt9/K3e7je6WkdEdhYWGNxlBWnyX9fm6fJf06OjrC0dERU6ZMwfz58zF37lxMmTIFsrKycHd3h5ycHH7//XfIysoiLy9PbFK24OBgjB07FidOnMCePXswY8YMnDp1Ct99912Z+8vOzoaurm6p2r1AcQ3jio63OudATk6O/3+GiIiIiIg+S7UzXHv06CFksI0ZMwYzZ86EiYkJvLy8hMwVIvp2aWho4Pvvv8eaNWvw9u3bGvVREhR79+4dpKSk0LdvX+zYsQOPHz8u1TY7O7vadVSfPn2KnTt3onv37pCSkoKRkRFkZWURHR0ttMnLy0NsbCwsLS0BFGcOnjt3rswgKgBoaWmVmsjq5s2b1TrWmlBTU4Ourq5YPcn8/HxcvXq1Rv19jpIAVEkGs729Pf7880+xc3bq1CmYmZkJGZD29vbCfxM+blOVzMuqsrW1RUFBAZ4+fQpjY2OxV0lg19rautQ4PiYrKyvU+60OFRUVGBgYVNh3VUlLS9f4PgGKH7n/tO7oxYsXP2tMZmZmyM/Px/Xr14Vld+/eFWr0VoelpSXy8/OF0iMyMjLw9vZGcHAwgoOD0bdv31IBbFtbW/j7++PChQto0qQJdu7cCaDs69WsWTNkZGRARkam1H2gqalZ7fESERERERF9KdXOcF20aJHw7z59+qBBgwaIiYmBiYlJqZnLiejbtHbtWrRu3Rp2dnaYM2cOrK2tISUlhdjYWNy+fRvNmzcXa//mzRtkZGSgqKgIf/31FyZPngwtLS04ODgAABYsWIDIyEi0atUKCxYsgJ2dHWrVqoVz584hMDAQsbGxYhlqHysqKhL6fv36NWJiYrBw4UKoqakJ30dKSkr46aefMGnSJNSpUwcNGjTAkiVLkJOTgyFDhgAorpv6yy+/oG/fvvD394eamhouXryIli1bwszMDB06dMCECRNw9OhRGBkZYfny5Xj9+nWp8eTk5Aj1SZ88eYJ58+ZBXl4enTp1qvH5/vnnn7Fo0SKYmJjA3Ny83H3XxLNnzxAXFye2TFdXFw8ePEBsbCzatGkDdXV1pKamYubMmTAyMhKCpf3790dAQACGDBmCKVOm4ObNm1i1ahVWrFghNvZ27dohKCgIbm5u2L17N65cuYKNGzdWOK6S6/opbW1tsUe/geJapZ6envDy8kJQUBBsbW3x7NkzREREwNraGm5ubvD394eVlRVGjhyJESNGQFZWFmfPnoWHhwc0NTVhYGCAS5cu4cGDB1BWVkadOnWqfA7nzJmDESNGQFtbG507d8abN28QHR2NMWPGlLtNfn6+cHxv3rzBnj17kJiYiClTplR5v58aO3YsWrdujWXLlqFbt244efJkpfVbK2Nubg5nZ2cMGzYM69atQ61atTBx4kQoKChUODle+/bt0a9fP9jZ2UFDQwOJiYmYNm0anJycxOrUDh06VKjN+vEPIvfv38fGjRvxww8/QE9PD8nJyUhJSYGXlxeA4rIA9+/fR1xcHOrXrw8VFRU4OzvD3t4e3bt3x5IlS2BqaorHjx/j6NGj6NGjxz9WhoOIiIiIiKgy1Q64fsre3l6imUxE9PUZGRnh+vXrWLhwIfz9/fH3339DTk4OlpaW8PPzw8iRI8Xaz5o1C7NmzQJQnCnaokULhIeHQ0NDA0BxvcaLFy9i0aJFmD9/Ph4+fAh1dXVYWVlh6dKlUFNTK3csWVlZ0NXVhUgkgqqqKszMzODt7Y2ff/5ZLLCzaNEiFBYWYuDAgXjz5g3s7Oxw8uRJIRNTQ0MDZ86cwaRJk9CuXTtIS0ujadOmQt3XwYMHIz4+Hl5eXpCRkcH48ePh5ORUajybNm3Cpk2bABRPRmRtbY1jx45VOvt8RSZOnIj09HR4e3tDSkoKgwcPRo8ePYQa2Z9j586dQtZgiXnz5qFbt24ICwvD7Nmz8fbtW+jq6sLV1RUzZswQHqdWU1NDeHg4Ro0ahebNm0NTUxOzZs0SJicCAAcHB+zcuRMzZszAtGnTYGJigoMHD6JJkyYVjqvkun4qPT29zHIEwcHBwuRVjx49gqamJr777jt07doVQHFQNjw8HNOmTUPLli2hoKCAVq1aoV+/fgCKJ6Py9vaGpaUl3r17h/v371f5HHp7e+P9+/dYsWIF/Pz8oKmpKfZofFlu3bolHF9JDd9169YJAcWa+O6777Bp0ybMnj0bs2bNgrOzM2bMmCFWN7Umtm3bhiFDhqBt27bQ0dFBYGAgbt26BXl5+XK3cXFxQWhoKKZNm4acnBzo6emha9euwvdACRMTEzg4OODly5di9WcVFRVx+/ZthIaG4sWLF9DV1cWoUaMwfPhwAEDPnj0RFhYGJycnvH79GsHBwfDx8cGxY8cwffp0DBo0CM+ePYOOjg7atm1bauI2IiIiIiKir0lUVMVCgn/++WeVOmzbtu1nDYiIiIi+nr///hv6+vo4ffp0jSciK1FUVAQTExOMHDkSEyZMkNAI/1lZWVnFPwpNBVB+DJqI/mWKZv87aqUTERHRf0fJ3waZmZliCWBlqXKGa/v27ctdV/LYoUgkqnYtRiIiIvp6zpw5g+zsbFhZWSE9PR2TJ0+GgYHBZ/+A+uzZM+zevRsZGRkYNGiQhEZLRERERET071flgGt5E2jk5ORg1apVWL16tTCLOREREX0b8vLyMG3aNNy7dw8qKipwcHDAjh07UKtWrc/qV1tbG5qamti4caNQ2oOIiIiIiOh/QZUDrp/WWCwsLMTWrVsREBAAKSkp/Prrr/D29pb4AImIiOjLcXFxgYuLi8T7rWLFIiIiIiIiov+cGk2aFRYWhmnTpuHZs2fw9/fHmDFjhElWiIiIiIiIiIiIiP5XVSvgGhUVhSlTpuDGjRv4+eefMWXKlApnFyciIiL6L8j0r7wwPhEREREREVCNgGuXLl1w+vRpDB48GAcPHoSOjs6XHBcRERERERERERHRN0dUVMUia1JSUpCRkYGSkhJEIlG57V6+fCmxwRERERF9TVlZWVBTU0NmJjNciYiIiIj+l1Xnb4MqZ7gGBwd/9sCIiIiIiIiIiIiI/suqHHD19vb+kuMgIiIiIiIiIiIi+uZJfe0BEBEREREREREREf1XMOBKREREREREREREJCEMuBIRERERERERERFJCAOuRERERERERERERBJS7YDr3LlzkZOTU2r5u3fvMHfuXIkMioiIiIiIiIiIiOhbJCoqKiqqzgbS0tJIT0+Htra22PIXL15AW1sbBQUFEh0gERER0deSlZUFNTU1ZGZmQlVV9WsPh4iIiIiIvpLq/G1Q7QzXoqIiiESiUsvj4+NRp06d6nZHRERERERERERE9J8hU9WG6urqEIlEEIlEMDU1FQu6FhQUIDs7GyNGjPgigyQiIiIiIiIiIiL6FlQ54Lpy5UoUFRVh8ODBCAgIgJqamrBOVlYWBgYGsLe3/yKDJCIiIiIiIiIiIvoWVDng6u3tDQAwNDRE69atISNT5U2JiIiIiIiIiIiI/idUu4br27dvERERUWr5yZMncfz4cYkMioiIiIiIiIiIiOhbVO2A69SpU1FQUFBqeVFREaZOnSqRQRERERERERERERF9i6odcE1JSYGlpWWp5ebm5rh7965EBkVERERERERERET0Lap2wFVNTQ337t0rtfzu3btQUlKSyKCIiIiIiIiIiIiIvkXVDrh269YN48aNQ2pqqrDs7t27mDhxIn744QeJDo6IiIiIiIiIiIjoW1LtgOuSJUugpKQEc3NzGBoawtDQEBYWFtDQ0MCyZcu+xBiJiIiIiIiIiIiIvgky1d1ATU0NFy5cwKlTpxAfHw8FBQVYW1ujbdu2X2J8RERERERERERERN8MUVFRUdHXHgQRERHRv1FWVhbU1NSQmZkJVVXVrz0cIiIiIiL6Sqrzt0G1M1znzp1b4fpZs2ZVt0siIiKifzW1QDVA/muPgoiKZjNXhIiIiP79qh1w/f3338Xe5+Xl4f79+5CRkYGRkREDrkRERERERERERPQ/q9oB1+vXr5dalpWVBR8fH/To0UMigyIiIiIiIiIiIiL6FklJohNVVVUEBARg5syZkuiOiIiIiIiIiIiI6JskkYArAGRmZiIzM1NS3RERERERERERERF9c6pdUmD16tVi74uKipCeno7t27ejc+fOEhsYERERERERERER0bem2gHXFStWiL2XkpKClpYWvL294e/vL7GBEREREREREREREX1rql1S4P79+2Kv1NRUXLx4EQsXLoSKisqXGCMRfWFz5sxB06ZNK2zj4+OD7t27/yPjoW+LSCTCwYMHv/YwymVgYICVK1cK76sz3qp8NmoiJCQEtWvX/ux+2rdvj3HjxgnvPz1WIiIiIiIi+udJrIYrEVVNRkYGfv75ZxgbG0NeXh5169ZF69atsW7dOuTk5AjtDAwMIBKJIBKJIC0tDT09PQwZMgSvXr0S6y8rKwvTp0+Hubk55OXloaOjA2dnZ4SFhaGoqKjMMdQk2LNq1SqEhIRU93Al6ksFv0o8ePBAOOcfvy5evCjWbt++fcL5trKywrFjx8TWFxUVYdasWdDV1YWCggKcnZ2RkpJS4b59fHwgEokwYsSIUutGjRoFkUgEHx+fzz7Gr6Hk2EQiEWRlZWFsbIy5c+ciPz//s/uuyf2fnp7+RUvgVOWz26dPH9y5c0fi+46NjcWwYcMk3u+n4uPj8cMPP0BbWxvy8vIwMDBAnz598PTpU4n0z8AxERERERF9y6pUUuDHH3+scodhYWE1HgzRf929e/fQunVr1K5dGwsXLoSVlRXk5ORw48YNbNy4EfXq1cMPP/wgtJ87dy58fX1RUFCAO3fuYNiwYRg7diy2b98OAHj9+jXatGmDzMxMzJ8/Hy1atICMjAyioqIwefJkdOjQQSJZdACgpqYmkX7+DT58+ABZWdly158+fRqNGzcW3mtoaAj/vnDhAvr164fAwEB07doVO3fuRPfu3XHt2jU0adIEALBkyRKsXr0aoaGhMDQ0xMyZM+Hi4oLExETIy8uXu199fX3s3r0bK1asgIKCAgDg/fv32LlzJxo0aPC5h/1Vubq6Ijg4GLm5uTh27BhGjRqFWrVqlVmKprLrU6Km97+Ojo4kDqlClX12FRQUhGssSVpaWhLv81PPnj1Dx44d0bVrV5w8eRK1a9fGgwcPcOjQIbx9+/aL75+IiIiIiOjfrkoZrmpqasJLVVUVERERuHLlirD+6tWriIiI+E8FZIi+hJEjR0JGRgZXrlxB7969YWFhgUaNGqFbt244evQo3N3dxdqrqKhAR0cH9erVg5OTE7y9vXHt2jVh/bRp0/DgwQNcunQJ3t7esLS0hKmpKXx9fREXFwdlZeVqjW/Dhg3Q19eHoqIievfujczMTGHdpyUF2rdvjzFjxmDcuHFQV1dH3bp1sWnTJrx9+xaDBg2CiooKjI2Ncfz4cWGbgoICDBkyBIaGhlBQUICZmRlWrVolNobIyEi0bNkSSkpKqF27Nlq3bo2HDx8iJCQEAQEBiI+PF7IHSzJuX79+jaFDh0JLSwuqqqro0KED4uPjhT5LMmM3b94MQ0PDCoOeQHGAVUdHR3jVqlVLWLdq1Sq4urpi0qRJsLCwwLx589CsWTOsWbMGQHF268qVKzFjxgx069YN1tbW2LZtGx4/flzpY+zNmjWDvr6+2A9XYWFhaNCgAWxtbcXanjhxAm3atEHt2rWhoaGBrl27IjU1VVhfkq0bFhYGJycnKCoqwsbGBjExMaXOy8dWrlwJAwMD4X1sbCy+//57aGpqQk1NDe3atRO7B6tKTk4OOjo6aNiwIX766Sc4Ozvj0KFDAP7v3lqwYAH09PRgZmYGALhx4wY6dOgABQUFaGhoYNiwYcjOzhb6rOn9/2lJgb///hv9+vVDnTp1oKSkBDs7O1y6dKnMbVNTU9GoUSOMHj263AxaoPLP7qdZ5iXXYvv27TAwMICamhr69u2LN2/eCG3evn0LLy8vKCsrQ1dXF0FBQaX2W1b5hM2bN6NHjx5QVFSEiYmJcN5LHDp0CCYmJpCXl4eTkxNCQ0MhEonw+vXrMo8tOjoamZmZ2Lx5M2xtbWFoaAgnJyesWLEChoaGKCoqgrGxMZYtWya2XVxcHEQiEe7evYuioiLMmTMHDRo0gJycHPT09DB27FgAxd8tDx8+xPjx44XPeonz58/D0dERCgoK0NfXx9ixY8WCvAYGBpg/f75wnho2bIhDhw7h2bNn6NatG5SVlWFtbS32/2GIiIiIiIgkrUoB1+DgYOFVt25d9O7dG/fv30dYWBjCwsJw79499O3bF5qaml96vETfrBcvXiA8PByjRo2CkpJSmW0+Dix86tGjRzh8+DBatWoFACgsLMTu3bvh6ekJPT29Uu2VlZUhI1P1efHu3r2LvXv34vDhwzhx4gSuX7+OkSNHVrhNaGgoNDU1cfnyZYwZMwY//fQTPDw84ODggGvXrqFTp04YOHCgUCqhsLAQ9evXx759+5CYmIhZs2Zh2rRp2Lt3LwAgPz8f3bt3R7t27ZCQkICYmBgMGzYMIpEIffr0wcSJE9G4cWOkp6cjPT0dffr0AQB4eHjg6dOnOH78OK5evYpmzZqhY8eOePnypdjxHThwAGFhYYiLi6vwuEoelW7Tpk2p4FRMTAycnZ3Flrm4uAiBzPv37yMjI0OsjZqaGlq1aiUW7CzP4MGDERwcLLzfunUrBg0aVKrd27dvMWHCBFy5cgURERGQkpJCjx49UFhYKNZu+vTp8PPzQ1xcHExNTdGvX79qPcr/5s0beHt74/z587h48SJMTEzQpUsXsUBgTSgoKODDhw/C+4iICCQnJ+PUqVM4cuQI3r59CxcXF6irqyM2Nhb79u3D6dOnMXr0aACSu/+zs7PRrl07PHr0CIcOHUJ8fDwmT55c6jwCQEJCAtq0aYP+/ftjzZo1FX5eP/bpZ7c8qampOHjwII4cOYIjR44gKioKixYtEtZPmjQJUVFR+OOPPxAeHo7IyMgqBb8DAgLQu3dvJCQkoEuXLvD09BQ+G/fv30evXr3QvXt3xMfHY/jw4Zg+fXqF/eno6CA/Px+///57mUFnkUhU6j4Giv+/RNu2bWFsbIwDBw5gxYoV2LBhA1JSUnDw4EFYWVkBKP6RoX79+pg7d67wWS85P66urujZsycSEhKwZ88enD9/XrgnSqxYsQKtW7fG9evX4ebmhoEDB8LLywsDBgzAtWvXYGRkBC8vr3ID5rm5ucjKyhJ7ERERERERVUe1a7hu3boVfn5+kJaWFpZJS0tjwoQJ2Lp1q0QHR/RfUpLVVZK9V0JTUxPKyspQVlbGlClTxNZNmTIFysrKUFBQQP369SESibB8+XIAwPPnz/Hq1SuYm5tLZHzv37/Htm3b0LRpU7Rt2xa//PILdu/ejYyMjHK3sbGxwYwZM2BiYgJ/f3/Iy8tDU1MTvr6+MDExwaxZs/DixQskJCQAAGrVqoWAgADY2dnB0NAQnp6eGDRokBBwzcrKQmZmJrp27QojIyNYWFjA29sbDRo0gIKCghBEK8k8VVBQwPnz53H58mXs27cPdnZ2MDExwbJly1C7dm3s379fGOuHDx+wbds22NrawtrauszjUVZWRlBQEPbt24ejR4+iTZs26N69u1jQNSMjA3Xr1hXbrm7dusJ5KvnfitpUZMCAATh//jwePnyIhw8fIjo6GgMGDCjVrmfPnvjxxx9hbGyMpk2bYuvWrbhx4wYSExPF2vn5+cHNzQ2mpqYICAjAw4cPcffu3UrHUaJDhw4YMGAAzM3NYWFhgY0bNyInJwdRUVFV7uNjRUVFOH36NE6ePIkOHToIy5WUlLB582Y0btwYjRs3xs6dO4V7skmTJujQoQPWrFmD7du348mTJxK7/3fu3Ilnz57h4MGDaNOmDYyNjdG7d2/Y29uLtbtw4QLat28PPz8/zJ8/v9J+K/rslqewsBAhISFo0qQJHB0dMXDgQERERAAoDgxv2bIFy5YtQ8eOHWFlZYXQ0NAqBc99fHzQr18/GBsbY+HChcjOzsbly5cBFGe1m5mZYenSpTAzM0Pfvn0rrRX83XffYdq0aejfvz80NTXRuXNnLF26FE+ePBHbZ3JysrCfvLw87Ny5E4MHDwYApKWlCfV2GzRogJYtW8LX1xcAUKdOHUhLSwtZwiUlIAIDA+Hp6Ylx48bBxMQEDg4OWL16NbZt24b3798L++7SpQuGDx8ufAdlZWWhRYsW8PDwgKmpKaZMmYKkpCSx8X4sMDBQ7MkefX39Ss8xERERERHRx6odcM3Pz8ft27dLLb99+3aZGUFEVLHLly8jLi4OjRs3Rm5urti6SZMmIS4uDgkJCULgxc3NDQUFBRU+zlwTDRo0QL169YT39vb2KCwsRHJycrnbfBy4lJaWhoaGhpClBvxf0PHjiXR+/fVXNG/eHFpaWlBWVsbGjRuRlpYGoDjQ4uPjAxcXF7i7u2PVqlVCdlt54uPjkZ2dDQ0NDSFwraysjPv374s9Yt+wYcNK61tqampiwoQJaNWqFVq0aIFFixZhwIABWLp0aYXbSZKWlhbc3NwQEhKC4OBguLm5lfn0QEpKCvr164dGjRpBVVVVKANQci5LfHyNdHV1AaBaExs9efJECKCXlJXJzs4utZ/KHDlyBMrKypCXl0fnzp3Rp08fzJkzR1hvZWUlVrc1KSkJNjY2YtngrVu3Fu5JSd3/cXFxsLW1RZ06dcptk5aWhu+//x6zZs3CxIkTq9RvRZ/d8hgYGEBFRUV4r6urK1yr1NRUfPjwQSxLtk6dOqV+wCnLx/eAkpISVFVVhX6Tk5PRokULsfYtW7astM8FCxYgIyMD69evR+PGjbF+/XqYm5vjxo0bAAA9PT24ubkJP8QePnwYubm58PDwAFCclf7u3Ts0atQIvr6++P333ysNHsfHxyMkJETsc+7i4oLCwkLcv3+/zOMt+Q6q7HvpY/7+/sjMzBRef/31V6Xng4iIiIiI6GNVf974/xs0aBCGDBmC1NRU4Y+yS5cuYdGiRWU+9kpExYyNjSESiUoFMBs1agQAZU6go6mpCWNjYwCAiYkJVq5cCXt7e5w9e1aYEKisH0D+KR/XNgWKHyX+eFnJI9clP8bs3r0bfn5+CAoKgr29PVRUVLB06VKxepnBwcEYO3YsTpw4gT179mDGjBk4deoUvvvuuzLHkJ2dDV1dXURGRpZa93GNzPLKOFSmVatWOHXqlPBeR0enVGbckydPhCy8kv998uSJEOAsef9pvdTyDB48WHhM+tdffy2zjbu7Oxo2bIhNmzZBT08PhYWFaNKkidhj+gAqvB5SUlKlApd5eXli7729vfHixQusWrUKDRs2hJycHOzt7UvtpzJOTk5Yt24dZGVloaenV+px/+peHy0tLYnc/1WZuEpLSwt6enrYtWsXBg8eDFVV1Uq3qeiz+2lJihJlfZ4k8UPml+pXQ0MDHh4e8PDwwMKFC2Fra4tly5YhNDQUADB06FAMHDgQK1asQHBwMPr06QNFRUUAxRPEJScn4/Tp0zh16hRGjhyJpUuXIioqqtR4S2RnZ2P48OFCrdePfTypXFn3fEWfg0/JyclBTk6uOqeCiIiIiIhITLUzXJctW4bJkycjKCgIbdu2Rdu2bbF8+XJMmjTpH80CI/rWaGho4Pvvv8eaNWtqPJN3SSmPd+/eQUpKCn379sWOHTvw+PHjUm2zs7OrVaszLS1NrJ+LFy9CSkqqShl0VRUdHQ0HBweMHDkStra2MDY2FstCLWFrawt/f39cuHABTZo0wc6dOwEAsrKypTIEmzVrhoyMDMjIyMDY2FjsJYm60nFxcWKBU3t7eyFjscSpU6eER9ANDQ2ho6Mj1iYrKwuXLl0q9Zh6eVxdXfHhwwfk5eXBxcWl1PoXL14gOTkZM2bMQMeOHWFhYYFXr15V+9i0tLSQkZEhFnT9tL5tdHQ0xo4diy5duqBx48aQk5PD8+fPq70vJSUlGBsbo0GDBlWqrWphYYH4+Hixz0p0dLRwT0rq/re2tkZcXJxYvd9PKSgo4MiRI5CXl4eLi0uN6td+/NmtCSMjI9SqVUvsx4lXr17hzp07NeqvhJmZWakJpGJjY6vdj6ysLIyMjMSuV5cuXaCkpIR169bhxIkTQjmBEgoKCnB3d8fq1asRGRmJmJgYIUO2vM96YmJiqc+5sbGxWHY0ERERERHR11btgKuUlBQmT56MR48e4fXr13j9+jUePXqEyZMni9V1JaLS1q5di/z8fNjZ2WHPnj1ISkpCcnIyfvvtN9y+fbvUZ+jNmzfIyMhAeno6Ll++jEmTJkFLSwsODg4Aih/r1dfXR6tWrbBt2zYkJiYiJSUFW7duha2trdiM7pWRl5eHt7c34uPjce7cOYwdOxa9e/cWMjYlwcTEBFeuXMHJkydx584dzJw5Uyy4c//+ffj7+yMmJgYPHz5EeHg4UlJSYGFhAaD4kev79+8jLi4Oz58/R25uLpydnWFvb4/u3bsjPDwcDx48wIULFzB9+vRqz0QeGhqKXbt24fbt27h9+zYWLlyIrVu3YsyYMUKbn3/+GSdOnEBQUBBu376NOXPm4MqVK0JGqkgkwrhx4zB//nwcOnQIN27cgJeXF/T09NC9e/cqjUNaWhpJSUlITEws83tVXV0dGhoa2LhxI+7evYszZ85gwoQJ1TpWoHg2+GfPnmHJkiVITU3Fr7/+iuPHj4u1MTExwfbt25GUlIRLly7B09OzSlmhn8vT01O4J2/evImzZ89izJgxGDhwoPBIuCTu/379+kFHRwfdu3dHdHQ07t27hwMHDpSa4ExJSQlHjx6FjIwMOnfuXGnflX12q0tZWRlDhgzBpEmTcObMGdy8eRM+Pj6Qkqr2f8bFDB8+HLdv38aUKVNw584d7N27FyEhIQDKn8TvyJEjGDBgAI4cOYI7d+4gOTkZy5Ytw7Fjx9CtWzehnbS0NHx8fODv7w8TExOxHxxCQkKwZcsW3Lx5E/fu3cNvv/0GBQUFNGzYEEDxZ/3PP//Eo0ePhAD/lClTcOHCBYwePRpxcXFISUnBH3/8UWrSLCIiIiIioq+txn+pPXv2DAkJCUhISKhRthPR/yIjIyNcv34dzs7O8Pf3h42NDezs7PDLL7/Az88P8+bNE2s/a9Ys6OrqQk9PD127doWSkhLCw8OhoaEBoLiG48WLFzFgwADMnz8ftra2cHR0xK5du7B06VKoqalVeWzGxsb48ccf0aVLF3Tq1AnW1tZYu3atRI9/+PDh+PHHH9GnTx+0atUKL168wMiRI4X1ioqKuH37Nnr27AlTU1MMGzYMo0aNwvDhwwEUTxTl6uoKJycnaGlpYdeuXRCJRDh27Bjatm2LQYMGwdTUFH379sXDhw9LTVxVFfPmzUPz5s3RqlUr/PHHH9izZ49YuRQHBwfs3LkTGzduhI2NDfbv34+DBw+iSZMmQpvJkydjzJgxGDZsGFq0aIHs7GycOHEC8vLyVR6HqqpquY+uS0lJYffu3bh69SqaNGmC8ePH1+gJAwsLC6xduxa//vorbGxscPnyZfj5+Ym12bJlC169eoVmzZph4MCBGDt2LLS1tau9r+pSVFTEyZMn8fLlS7Ro0QK9evVCx44dsWbNGqGNJO5/WVlZhIeHQ1tbG126dIGVlRUWLVpUZqBbWVkZx48fR1FREdzc3CrMVK/ss1sTS5cuhaOjI9zd3eHs7Iw2bdqgefPmNe4PKM7I3r9/P8LCwmBtbY1169Zh+vTpAFDuY/WWlpZQVFTExIkT0bRpU3z33XfYu3cvNm/ejIEDB4q1HTJkCD58+FCq5FDt2rWxadMmtG7dGtbW1jh9+jQOHz4snJ+5c+fiwYMHMDIyEmovW1tbIyoqCnfu3IGjoyNsbW0xa9Ys6OnpfdY5ICIiIiIikjRRUTVnHnn79i3GjBmDbdu2CfXPpKWl4eXlhV9++UWoz0ZERETfngULFmD9+vUSmSzq3Llz6NixI/76668a/QDyb5CVlVUcvJ8KoOq/mRDRF1I0W7KThhIRERFVVcnfBpmZmZXO7VHtDNcJEyYgKioKhw8fFkoK/PHHH4iKiqry7M1ERET077B27VrExsbi3r172L59O5YuXQpvb+/P6jM3Nxd///035syZAw8Pj2822EpERERERFQTlc9c8okDBw5g//79aN++vbCsS5cuUFBQQO/evbFu3TpJjo+IiIi+oJSUFMyfPx8vX75EgwYNMHHiRPj7+39Wn7t27cKQIUPQtGlTbNu2TUIjJSIiIiIi+jZUu6SAoqIirl69KkxiU+LWrVto2bJljWdfJyIiIvq3YUkBon8XlhQgIiKir+WLlhSwt7fH7Nmz8f79e2HZu3fvEBAQIDYDMREREREREREREdH/mmqXFFi5ciVcXV1Rv3592NjYAADi4+MhLy+PkydPSnyARERERF9bpn/lv2ITEREREREBNSgpAAA5OTnYsWMHbt++DQCwsLCAp6cnFBQUJD5AIiIioq+lOo8NERERERHRf1d1/jaoVoZrXl4ezM3NceTIEfj6+n7WIImIiIiIiIiIiIj+a6pVw7VWrVpitVuJiIiIiIiIiIiI6P9Ue9KsUaNGYfHixcjPz/8S4yEiIiIiIiIiIiL6ZlV70qzY2FhEREQgPDwcVlZWUFJSElsfFhYmscERERERERERERERfUuqHXCtXbs2evbs+SXGQkRERERERERERPRNq3bANTg4+EuMg4iIiIiIiIiIiOibV+UaroWFhVi8eDFat26NFi1aYOrUqXj37t2XHBsRERERERERERHRN6XKAdcFCxZg2rRpUFZWRr169bBq1SqMGjXqS46NiIiIiIiIiIiI6JtS5YDrtm3bsHbtWpw8eRIHDx7E4cOHsWPHDhQWFn7J8RERERERERERERF9M6occE1LS0OXLl2E987OzhCJRHj8+PEXGRgRERERERERERHRt6bKAdf8/HzIy8uLLatVqxby8vIkPigiIiIiIiIiIiKib5FMVRsWFRXBx8cHcnJywrL3799jxIgRUFJSEpaFhYVJdoRERERERERERERE34gqB1y9vb1LLRswYIBEB0NERERERERERET0LatywDU4OPhLjoOIiIiIiIiIiIjom1flGq5EREREREREREREVDEGXImIiIiIiIiIiIgkhAFXIiIiIiIiIiIiIglhwJWIiIiIiIiIiIhIQhhwJSIiIiIiIiIiIpIQBlyJiIiIiIiIiIiIJIQBVyIiIiIiIiIiIiIJkfnaAyAiIiL6t1MLVAPkv/YoiP53Fc0u+tpDICIiIqoyZrgSERERERERERERSQgDrkREREREREREREQSwoArERERERERERERkYQw4EpEREREREREREQkIQy4EhEREREREREREUkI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H374Abdu3cLKlSsBAIqKijh58iRevnyJFi1aoFevXujYsaPwY0aJjh07wsTEBG3btkWfPn3www8/CHWIyxIcHAwvLy9MnDgRZmZm6N69O2JjY4WMaSIiIiIion+CqKiqM1wQERFRlbm6usLY2LhUEJGqxsfHB69fv8bBgwe/6jiysrKKJ7ObCkD+qw6F6H9a0Wz+yUJERERfV8nfBpmZmVBVVa2wLTNciYiIJOjVq1c4cuQIIiMj4ezs/LWHQ0RERERERP8w1nAlIiKSoMGDByM2NhYTJ04USkEQERERERHR/w6WFCAiIiIqB0sKEP07sKQAERERfW0sKUBERERERERERET0FTDgSkRERERERERERCQhrOFKREREVIlM/8ofGyIiIiIiIgKY4UpEREREREREREQkMQy4EhEREREREREREUkIA65EREREREREREREEsKAKxEREREREREREZGEMOBKREREREREREREJCEMuBIRERERERERERFJCAOuRERERERERERERBLCgCsRERERERERERGRhDDgSkRERERERERERCQhDLgSERERERERERERSQgDrkREREREREREREQSwoArERERERERERERkYQw4EpEREREREREREQkIQy4EhEREREREREREUkIA65EREREREREREREEsKAKxEREREREREREZGEMOBKREREREREREREJCEMuBIRERERERERERFJCAOuRERERERERERERBLCgCsRERERERERERGRhDDgSkRERERERERERCQhDLgSERERERERERERSYjM1x4AERER0b+dWqAaIP+1R0H0v6FodtHXHgIRERHRZ2GGKxEREREREREREZGEMOBKREREREREREREJCEMuBIRERERERERERFJCAOuRERERERERERERBLCgCsRERERERERERGRhDDgSvQvFBkZCZFIhNevX0u0Xx8fH3Tv3l2iff4XzZkzB02bNi13/Ze6PvRtE4lEOHjw4Ncexv+MkJAQ1K5d+2sPg4iIiIiIqBQGXOk/p7yg4qdBspL3Ja+6deuiZ8+euHfvXrl9z5kzR2gvIyMDTU1NtG3bFitXrkRubq7EjsHBwQHp6elQU1OTWJ8AsGrVKoSEhFS5fVUCiz4+PmLn8dOXgYFBue1cXV2Ffh48eIAhQ4bA0NAQCgoKMDIywuzZs/Hhwwex/SUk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ouTp6amYmBgtW7bM6b/v70lWVpY6deqkG264QQEBAerbt69KSkocYn788UdlZGSoSZMm8vHxUb9+/XTw4EGHmH379unee++Vt7e3AgICNGLECJ09e9YhZvXq1YqPj5eHh4fCw8OVk5NzQT6c/841a9YsxcbGytfXV76+vkpMTNQnn3xijVPbhmPChAmy2WwaNmyYtY761m/jxo2TzWZzWKKioqxx6lu/fffdd3r00UfVpEkTeXl5KSYmRlu2bLHGuba6SgYAAAAXmD9/vnF3dzf/+te/zI4dO0x6errx9/c3Bw8erOvUfteWLVtmXnrpJfPhhx8aSWbRokUO4xMmTDB+fn4mNzfXbNu2zdx3332mVatWpqqqyorp0aOHadeundmwYYNZu3atCQ8PN6mpqdb4iRMnTGBgoBkwYIApLi428+bNM15eXiY7O9uKKSgoMI0aNTITJ040O3fuNC+//LJxc3MzRUVF1/0YNFQpKSlmzpw5pri42NjtdtOzZ08TGhpqKisrrZhBgwaZkJAQs3LlSrNlyxZz6623mttuu80aP3v2rImOjjbJyclm69atZtmyZaZp06Zm9OjRVsyePXuMt7e3ef75583OnTvN9OnTTaNGjUxeXp4Vw/nvfIsXLzZLly41u3fvNiUlJebFF180bm5upri42BhDbRuKTZs2mZYtW5rY2FgzdOhQaz31rd8yMzPNLbfcYvbv328tP/zwgzVOfeuvo0ePmrCwMPP444+bjRs3mj179phPP/3UfPXVV1YM11ZXh4YrAADARXTu3NlkZGRYr6urq01wcLDJysqqw6zwUz9vuNbU1JigoCDzt7/9zVp3/Phx4+HhYebNm2eMMWbnzp1Gktm8ebMV88knnxibzWa+++47Y4wxM2fONI0bNzanTp2yYkaNGmUiIyOt1w8//LC59957HfJJSEgwzzzzjFN/x9+zQ4cOGUlmzZo1xphztXRzczPvv/++FbNr1y4jyXzxxRfGmHMNeRcXF3PgwAErZtasWcbX19eq58iRI80tt9zisK/+/fublJQU6zXn/6+jcePG5q233qK2DURFRYWJiIgw+fn5JikpyWq4Ut/6LzMz07Rr1+6iY9S3fhs1apS5/fbbax3n2urqMaUAAADAz5w+fVqFhYVKTk621rm4uCg5OVlffPFFHWaGSykrK9OBAwcc6ubn56eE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\n"
          },
          "metadata": {}
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "df[\"Order Date\"] = pd.to_datetime(df[\"Order Date\"])\n",
        "\n",
        "df[\"Month\"] = df[\"Order Date\"].dt.to_period(\"M\")\n",
        "\n",
        "monthly_sales = df.groupby(\"Month\")[\"Sales\"].sum()\n",
        "\n",
        "print(monthly_sales.head())\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "FyOFpEfh5nI6",
        "outputId": "2c17d3a8-6d83-4892-e053-72e7e59c50f9"
      },
      "execution_count": 25,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Month\n",
            "2014-01    14236.895\n",
            "2014-02     4519.892\n",
            "2014-03    55691.009\n",
            "2014-04    28295.345\n",
            "2014-05    23648.287\n",
            "Freq: M, Name: Sales, dtype: float64\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "plt.figure(figsize=(12,5))\n",
        "\n",
        "monthly_sales.plot(kind=\"line\", marker=\"o\")\n",
        "\n",
        "plt.title(\"Monthly Sales Trend\")\n",
        "plt.xlabel(\"Month\")\n",
        "plt.ylabel(\"Total Sales\")\n",
        "plt.xticks(rotation=45)\n",
        "plt.grid()\n",
        "plt.show()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 295
        },
        "id": "20jDaY_V5a2b",
        "outputId": "8bfe48af-d4a7-499c-b6c6-174986dd38c5"
      },
      "execution_count": 26,
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 1200x500 with 1 Axes>"
            ],
            "image/png": "iVBORw0KGgoAAAANSUhEUgAABAcAAAH2CAYAAAAMMuVZAAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjEwLjAsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvlHJYcgAAAAlwSFlzAAAPYQAAD2EBqD+naQAA6ThJREFUeJzs3Xl80/X9B/DXN0mT9D7pXaDclHKjCOKBcomi4DUQp9sY7MdknvOajsNjDp3Oa9Opc+qAeYuiWK2Kgli5C5RylgK97za90qTJ9/dH8v22pVfSfnO1r+fjwWaTb/L99Pgm+b6/70MQRVEEEREREREREfVbKk8vgIiIiIiIiIg8i8EBIiIiIiIion6OwQEiIiIiIiKifo7BASIiIiIiIqJ+jsEBIiIiIiIion6OwQEiIiIiIiKifo7BASIiIiIiIqJ+jsEBIiIiIiIion6OwQEiIiIiIiKifo7BASIiIgIACIKAVatWdbvdW2+9BUEQcObMGdcvqocEQcDatWs9vQyv8v3330MQBHz//feeXgoREXkhBgeIiIhcTDqZFgQBP/74Y7v7RVFEUlISBEHANddc49K1/PTTT1i7di2qq6tduh9nbdmyBZdddhmio6MREBCAIUOG4Oabb0ZaWpqnl9atyy+/XP79dvWPwQoiIvJmGk8vgIiIqL/Q6/XYtGkTZsyY0eb2H374Afn5+dDpdC5fw08//YR169bhV7/6FcLCwly+P0f87W9/w/3334/LLrsMDz/8MAICAnDq1Cl88803ePfddzFv3jxPL7FLjzzyCH7729/KX+/Zswcvvvgi/vSnP2H06NHy7ePGjfPE8oiIiBzC4AAREZGbzJ8/Hx988AFefPFFaDQtb8GbNm3C5MmTUV5e7sHVeUZzczMef/xxzJ49G19//XW7+0tLSz2wKufMnj27zdd6vR4vvvgiZs+ejcsvv7zTx9XX1yMwMNDFqyMiInIMywqIiIjcZMmSJaioqEB6erp8m8lkwocffohbbrmlw8fU19fjvvvuQ1JSEnQ6HUaOHIm//e1vEEWxzXZSv4DNmzcjNTUVOp0OY8aMaZOWv3btWtx///0AgOTkZDnd/fzeAV09R0duv/12REVFwWw2t7tvzpw5GDlyZKePLS8vh8FgwMUXX9zh/dHR0fJ/m0wmrF69GpMnT0ZoaCgCAwNxySWXYNu2bV2uT1JQUIDf/OY3iImJkb+3N998s912L730EsaMGYOAgACEh4djypQp2LRpk0P76MzatWshCAKys7Nxyy23IDw8vE0GyYYNGzB58mT4+/sjIiICixcvRl5eXpvnuPzyy5Gamors7GzMnDkTAQEBSEhIwNNPP91uf/n5+Vi4cCECAwMRHR2Ne+65B01NTb36HoiIqG9jcICIiMhNBg8ejGnTpuF///uffNuXX36JmpoaLF68uN32oiji2muvxd///nfMmzcPzz33HEaOHIn7778f9957b7vtf/zxR/z+97/H4sWL8fTTT8NoNOKGG25ARUUFAOD666/HkiVLAAB///vf8d///hf//e9/MWDAAIefoyO//OUvUVFRga+++qrN7cXFxfjuu+9w6623dvrY6Oho+Pv7Y8uWLaisrOx0OwAwGAx44403cPnll2P9+vVYu3YtysrKMHfuXGRmZnb52JKSElx00UX45ptvsGrVKrzwwgsYNmwYli1bhueff17e7vXXX8edd96JlJQUPP/881i3bh0mTJiAXbt2dfn8jrrpppvQ0NCAv/zlL1i+fDkA4Mknn8Rtt92G4cOH47nnnsPdd9+Nb7/9Fpdeemm73hBVVVWYN28exo8fj2effRajRo3Cgw8+iC+//FLeprGxEVdeeSW++uorrFq1Co888gh27NiBBx54QJHvgYiI+iiRiIiIXOo///mPCEDcs2eP+PLLL4vBwcFiQ0ODKIqieNNNN4kzZ84URVEUBw0aJF599dXy4zZv3iwCEJ944ok2z3fjjTeKgiCIp06dkm8DIGq12ja3HTx4UAQgvvTSS/JtzzzzjAhAzM3NbbdOR59D+n6k57BYLGJiYqL4i1/8os3zPffcc6IgCOLp06e7/PmsXr1aBCAGBgaKV111lfjkk0+K+/bta7ddc3Oz2NTU1Oa2qqoqMSYmRvzNb37T7ntZs2aN/PWyZcvEuLg4sby8vM12ixcvFkNDQ+Xfx3XXXSeOGTOmy/V254MPPhABiNu2bZNvW7NmjQhAXLJkSZttz5w5I6rVavHJJ59sc/vhw4dFjUbT5vbLLrtMBCC+88478m1NTU1ibGyseMMNN8i3Pf/88yIA8f3335dvq6+vF4cNG9ZuXURERBJmDhAREbnRzTffjMbGRnz++eeora3F559/3mlJwdatW6FWq3HnnXe2uf2+++6DKIptrhYDwKxZszB06FD563HjxiEkJASnT592eH09eQ6VSoWlS5fis88+Q21trXz7xo0bMX36dCQnJ3e5z3Xr1mHTpk2YOHEivvrqKzzyyCOYPHkyJk2ahKNHj8rbqdVqaLVaAIDVakVlZSWam5sxZcoU7N+/v9PnF0URH330ERYsWABRFFFeXi7/mzt3LmpqauTHh4WFIT8/H3v27On6B9VD//d//9fm648//hhWqxU333xzm3XFxsZi+PDh7UomgoKC2mRiaLVaXHjhhW1+P1u3bkVcXBxuvPFG+baAgACsWLHCJd8TERH1DQwOEBERudGAAQMwa9YsbNq0CR9//DEsFkubk7jWzp49i/j4eAQHB7e5XeqAf/bs2Ta3Dxw4sN1zhIeHo6qqyuH19fQ5brvtNjQ2NuKTTz4BABw/fhz79u3DL3/5S4f2u2TJEuzYsQNVVVX4+uuvccstt+DAgQNYsGABjEajvN3bb7+NcePGQa/XIzIyEgMGDMAXX3yBmpqaTp+7rKwM1dXVeO211zBgwIA2/379618DaGl8+OCDDyIoKAgXXnghhg8fjjvuuAM7d+506HtwxPmBkpMnT0IURQwfPrzd2o4ePdquIWNiYiIEQWhz2/m/n7Nnz2LYsGHttuuq9wMRERGnFRAREbnZLbfcguXLl6O4uBhXXXWVYiMF1Wp1h7eL5zUvdMVzpKSkYPLkydiwYQNuu+02bNiwAVqtFjfffLPD+waAkJAQzJ49G7Nnz4afnx/efvtt7Nq1C5dddhk2bNiAX/3qV1i4cCHuv/9+REdHQ61W46mnnkJOTk6nz2m1WgEAt956K26//fYOt5HGDI4ePRrHjx/H559/jrS0NHz00Uf45z//idWrV2PdunVOfS8d8ff3b7c2QRDw5ZdfdvizDwoKavO1Er9jIiKijjA4QERE5GaLFi3C7373O/z888947733Ot1u0KBB+Oabb1BbW9sme+DYsWPy/c46/2qykm677Tbce++9KCoqwqZNm3D11VcjPDy8x883ZcoUvP322ygqKgIAfPjhhxgyZAg+/vjjNt/HmjVrunyeAQMGIDg4GBaLBbNmzep2v4GBgfjFL36BX/ziFzCZTLj++uvx5JNP4uGHH4Zer+/x99ORoUOHQhRFJCcnY8SIEYo856BBg5CVlQVRFNv8nI4fP67I8xMRUd/EsgIiIiI3CwoKwiuvvIK1a9diwYIFnW43f/58WCwWvPzyy21u//vf/w5BEHDVVVc5ve/AwEAAaNcFXwlLliyBIAi46667cPr06S6nFEgaGhqQkZHR4X1STwUpHV66at76KvmuXbs6fbxErVbjhhtuwEcffYSsrKx295eVlcn/ff5UBq1Wi5SUFIii2OGoxt66/vrroVarsW7dunZX/0VR7HJKRGfmz5+PwsJCfPjhh/JtDQ0NeO2113q9XiIi6ruYOUBEROQBnaW3t7ZgwQLMnDkTjzzyCM6cOYPx48fj66+/xqeffoq77767TeNAR02ePBkA8Mgjj2Dx4sXw8/PDggUL5KBBbwwYMADz5s3DBx98gLCwMFx99dXdPqahoQHTp0/HRRddhHnz5iEpKQnV1dXYvHkzduzYgYULF2LixIkAgGuuuQYff/wxFi1ahKuvvhq5ubl49dVXkZKSgrq6ui7389e//hXbtm3D1KlTsXz5cqSkpKCyshL79+/HN998I49RnDNnDmJjY3HxxRcjJiYGR48excsvv4yrr766Xe8HJQwdOhRPPPEEHn74YZw5cwYLFy5EcHAwcnNz8cknn2DFihX44x//6NRzLl++HC+//DJuu+027Nu3D3Fxcfjvf/+LgIAAxddPRER9B4MDREREXkqlUuGzzz7D6tWr8d577+E///kPBg8ejGeeeQb33Xdfj57zggsuwOOPP45XX30VaWlpsFqtyM3NVSQ4ANhKCz7//HPcfPPN0Ol03W4fFhaG119/HV988QX+85//oLi4GGq1GiNHjsQzzzzTZlLDr371KxQXF+Nf//oXvvrqK6SkpGDDhg344IMP8P3333e5n5iYGOzevRuPPfYYPv74Y/zzn/9EZGQkxowZg/Xr18vb/e53v8PGjRvx3HPPoa6uDomJibjzzjvx6KOP9vhn0p2HHnoII0aMwN///ne5r0FSUhLmzJmDa6+91unnCwgIwLfffos//OEPeOmllxAQEIClS5fiqquuwrx585RePhER9RGCyA42REREpJBPP/0UCxcuxPbt23HJJZd4ejlERETkIAYHiIiISDHXXHMNjh49ilOnTrm0+SEREREpi2UFRERE1GvvvvsuDh06hC+++AIvvPACAwNEREQ+hpkDRERE1GuCICAoKAi/+MUv8Oqrr0Kj4fUHIiIiX8J3biIiIuo1Xmsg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JcwcICIiIiIioq5hcECGLOUFg6FVC/jueAE2Z1xudVspc4A9B4iIiIiIiKizGByQqX4xwfjTddbygi3HUFDZvLzgSm09SquNAID4EAYHiIiIiIiIqHMYHJCxB6/thQFxwSirNuKp/x5tVl6QY21GGOKvRZBO645DJCIiIiIiIg/A4ICMadUqvHjnEGhUAr7NzMeWw7lN7mczQiIiIiIiInIEBgdkLjkuGIuuSwIALNt8FEVXam33ZZdYgwMhbEZIREREREREncfggAL88dok9IsJQmm1EUs3H7XdfslaVsBmhERERERERNQVDA4ogI9GhZdmDIFaJeCrI3nYai0vkIIDHGNIREREREREXcHggEIMjNdj4bW9AABLNx9FQYUBJ/IrAABXao0wmcW2Hk5ERERERETUKgYHFGTRdb3RNzoIxVV1mPji9zhfZOk58OI3pzD+hZ3YdjS3nT0QERERERERNcfggIL4aFS4bVg8AMBgNDe5L6/cgAUb0xkgICIiIiIiog5jcEBBTGYR7/10vsX7pKKCFVsyWWJAREREREREHcLggIKkZZUgt9zQ6v0igNxyA9KySlx3UERERERERKR4DA4oSEFl64GBzmxHREREREREBDA4oChRQTqHbkdEREREREQEMDigKKMSwxCr10Fo5X4BQKxeh1GJYa48LCIiIiIiIlI4BgcURK0SsOymZABoFiCQfl52UzLUqtbCB0RERERERETNMTigMNMGxmLNrGGI0TctHYjR67Bm1jBMGxjrpiMjIiIiIiIipdK4+wCo46YNjMWU5BikZZWgoNKAqCBLKQEzBoiIiIiIiKgzGBxQKLVKwNhe4e4+DCIiIiIiIvIALCsgIiIiIiIi8nIMDhARERERERF5OQYHiIiIiIiIiLwcgwMdtHr1avTs2RM6nQ6jR49GWlqauw+JiIiIiIiIqEsYHOiATz75BIsXL8ayZcuQnp6OIUOGYOrUqSgoKHD3oRERERERERF1GoMDHfCPf/wD999/P+bNm4fk5GS8+eab8Pf3x7vvvuvuQyMiIiIiIiLqNI4ytFNdXR0OHDiAJUuW2G5TqVSYPHkyUlNTW3xMbW0tamtrbT9XVFQAAIxGI4xGo3MPmIi6TFqnXK9EysF1S6QsXLNEzmfv+mJwwE5FRUUwmUyIjo5ucnt0dDROnDjR4mOee+45rFixotnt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1QIAcnJysG7dOuzevbtJF9aWlJWVAbC80UlvalL64oABA5CRkYFZs2bh+++/x1dffYU1a9Zg165dmDlzprNeLpHiuWLN/rqj8pNPPon333/f1lhJWs9xcXGIjIxkGRBRO1z9WatSqWzlellZWTh79izUarVtm8DAQISGhjrxFRMpmyvWrFarbfGkXxAEBAUFYfLkydi0aRNycnJsQQMi6gI3ZSwojtlstv33unXrxGuuuUa86667xKKiIvGNN94QVSqVePfdd4tDhw4Vk5OTbSn/jR/3a5mZmWJiYqL4v//7v7bbpFQpURTFtWvXioIgiL179xYPHDggiqKl3GDr1q3i6dOnHf0SiTyKq9Zse+mQjzzyiDhu3DhbEyYiap2r1m3jsrwNGzaIffv2FYODg8XPP/9c/O6778SnnnpK7Natm3ju3DknvEoiz+GO78eNH282m8Vx48aJs2fPFuvq6hz50oi8EkcZdoDYqCnR+vXr8c477yA+Ph6vvvoqvvjiC+zYsQOhoaF4/fXXodVqYTKZWk2Vys7Oxs0334yqqir4+vpixowZtnKBxo974oknMGPGDAwfPtw1L5LIg7hjzUpOnDiBt956C++99x5++OEHDB482LkvlshDuGrd1tXVwcfHBwCwZ88erF27Fp999hm6d+8OjUaD9evXY+jQoa550UQK5qo129o47//5n//B4cOHsWPHDgQEBDjvhRJ5AQYHOqjxG+C6devw7rvvIj4+HqtWrUJ0dLTtjau+vr7VngCiKOLFF1/Ejz/+iIcffhh79+7FJ598grvvvtv2BmgwGKDT6Vz2uog8lavWbOMvO0eOHMG6devw3XffYcOGDRgyZIhrXiyRh3DVum0cIACAM2fOICgoCFqtFmFhYc5/oUQewh2ftZKKigoUFRXhqquucu6LJPIC7GjXQVKNlCAImDdvHgDLm+Cjjz6KZ599Ft26dYMoim02CxQEAffeey+io6MxZcoU24nDRx99BFEUsWzZMuh0ujYjq0RkH1etWbVabfvyM2jQINx777147LHHEBMT45LXSeRJXLVufXx8mpys9OrVi2MLiTrBHZ+1AFBfX4/g4GAEBwc7/0USeQE2JOyExk1U5s2bh7lz5+LUqVP49ttv7d5HTEwM5syZA8DSvfWBBx7AzJkz8fHHH2PFihUALA3PNm/ezO6rRF3kqjWrUqmwadMmAEBKSgoDA0Rd4Kp1q9FobJ+1DAwQdZ4rP2ulNcvJXUSOxbKCLmicQnXjjTdCo9Hg888/b3Hb3NxcZGdno7S0FJMnT7ZlBEhfRgRBwOXLl/Gvf/0Ln3zyCWbOnIny8nKsWrUKly5dQlxcnKteFpHH4polUh6uWyJl4ZolUi6G27qgcQpVjx49UFJS0qx+EQAOHz6Mm2++Gb6+vsjPz0dsbCyWLl2KqVOnIiwsrMnIswceeACiKOLpp59GSEgI9u3bxzc+IgfhmiVSHq5bImXhmiVSLpYVdJEgCCgqKsKhQ4fw5JNPNnvjKywsxMyZM3HPPffg66+/RmZmJoYMGYJnnnkGr732GgoLC5t0Xo2NjUVWVhaCgoKwZ88eTikgcjCuWSLl4bolUhauWSKFcsZ8RG9UU1PT4u3Hjh0Te/bsKe7fv7/J7Y8//rg4aNAgceXKlWJVVZXt9rVr14ohISFienq6U4+XyNtxzRIpD9ctkbJwzRIpCzMHHKS1sYNGoxH19fWorq4GANTU1AAAnn/+eUyaNAlr1qzBmTNnbNvfeOONSE9P52xlIifjmiVSHq5bImXhmiVSFjYkdIFRo0YhMDAQO3fuBADU1tbC19cXADBy5EgkJSXho48+4uhCIpngmiVSHq5bImXhmiWSH2YOOFhVVRUqKytRUVFhu+2tt97CsWPH8Pvf/x4A4Ovri/r6egDAxIkTUVVVBQB84yNyA65ZIuXhuiVSFq5ZImVgcMCBMjMzcfvtt+Oaa65B//798cEHHwAA+vfvj1WrVmH79u2YMWMGjEajrclKQUEBAgICUF9fDyZxELkW1yyR8nDdEikL1yyRcnCUoYNkZmZi4sSJuPfeezFixAgcOHAA8+bNQ3JyMoYOHYqbb74ZAQEB+OMf/4jBgwejX79+8PHxwdatW/Hzzz9Do+GvgsiVuGaJlIfrlkhZuGaJlIU9BxygpKQEd999N/r164dVq1bZbp80aRIGDRqE1157zXZbZWUl/v73v6OkpAQ6nQ4LFixAcnKyOw6byGtxzRIpD9ctkbJwzRIpD8NxDmA0GlFWVoY777wTAGA2m6FSqZCYmIiSkhIAgCiKEEURQUFBeOGFF5psR0SuxTVLpDxct0TKwjVLpDxceQ4QHR2NjRs3YsKECQAAk8kEAIiPj7e9uQmCAJVK1aQRiyAIrj9YIuKaJVIgrlsiZeGaJVIeBgccpHfv3gAs0U6tVgvAEg0tKCiwbfPcc89h7dq1tk6sfPMjch+uWSLl4bolUhauWSJlYVmBg6lUKoiiaHtjkyKjS5cuxd///nccPHiQzVWIZIRrlkh5uG6JlIVrlkgZmDngBFKPR41Gg4SEBLz00ktYuXIl9u/fjyFDhrj56Ijo17hmiZSH65ZIWbhmieSPITonkKKhWq0Wb7/9NoKDg7Fnzx4MGzbMzUdGRC3hmiVSHq5bImXhmiWSP2YOONHUqVMBAD/99BNGjBjh5qMhovZwzRIpD9ctkbJwzRLJlyBKOT7kFFVVVQgICHD3YRCRnbhmiZSH65ZIWbhmieSJwQEiIiIiIiIiL8eyAiIiIiIiIiIvx+AAERERERERkZdjcICIiIiIiIjIyzE4QEREREREROTlGBwgIiIiIiIi8nIMDhARERERERF5OQYHiIiIyKMJgoDPP//c3YdBREQkawwOEBERkVPMnTsXgiDgwQcfbHbfwoULIQgC5s6d67DnW758OVJSUhy2PyIiIm/C4AARERE5TUJCAj7++GPU1NTYbjMYDPjwww/RvXt3Nx4ZERERNcbgABERETnNsGHDkJCQgE2bNtlu27RpE7p3746hQ4fabqutrcWf/vQnREVFQafTYfz48di3b5/t/h9++AGCIGDHjh0YMWIE/P39MW7cOJw8eRIAsH79eqxYsQKHDh2CIAgQBAHr16+3Pb6oqAi33XYb/P390bt3b3zxxRfOf/FEREQKwuAAEREROdX8+fOxbt0628/vvvsu5s2b12Sbxx57DJ999hnee+89pKenIykpCVOnTkVJSUmT7Z588km8/PLL2L9/PzQaDebPnw8AmDlzJh555BEMGDAAubm5yM3NxcyZM22PW7FiBe666y4cPnwYN9xwA+65555m+yYiIvJmDA4QERGRU82aNQt79uzBhQsXcOHCBezduxezZs2y3V9VVYU1a9bgxRdfxG9/+1skJyfj7bffhp+fH955550m+/q///s/XHPNNUhOTsYTTzyBn376CQaDAX5+fggMDIRGo0FMTAxiYmLg5+dne9zcuXNx9913IykpCc8++yyuXLmCtLQ0l/0bEBERyZ3G3QdAREREni0yMhLTp0/H+vXrIYoipk+fjoiICNv9Z8+ehdFoxNVXX227TavVYtSoUTh+/HiTfQ0ePNj237GxsQCAgoKCdvsXNH5cQEAAgoODUVBQ0KXXRURE5EkYHCAiIiKnmz9/PhYtWgQAWL16daf3o9Vqbf8tCAIAwGw2d+hx0mPteRwREZG3YFkBEREROd20adNQV1cHo9GIqVOnNrmvV69e8PHxwd69e223GY1G7Nu3D8nJyXY/h4+PD0wmk8OOmYiIyJswc4CIiIicTq1W20oE1Gp1k/sCAgKwYMECPProowgLC0P37t2xcuVKVFdX47777rP7OXr27ImsrCxkZGSgW7duCAoKgq+vr0NfBxERkadicICIiIhcIjg4uNX7nn/+eZjNZsyePRuVlZUYMWIEvvnmG4SGhtq9/zvuuAObNm3CpEmTUFZWhnXr1mHu3LkOOHIiIiLPJ4iiKLr7IIiIiIiIiIjIfdhzgIiIiIiIiMjLMThARERERERE5OUYHCAiIiIiIiLycgwOEBEREREREXk5BgeIiIiIiIiIvByDA0RERERERERejsEBIiIiIiIiIi/H4AARERERERGRl2NwgIiIiIiIiMjLMThARERERERE5OUYHCAiIiIiIiLycv8PrcqLAVMlcwMAAAAASUVORK5CYII=\n"
          },
          "metadata": {}
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "category_profit = df.groupby(\"Category\")[\"Profit\"].sum()\n",
        "\n",
        "plt.figure(figsize=(8,5))\n",
        "category_profit.plot(kind=\"bar\", color=\"purple\")\n",
        "\n",
        "plt.title(\"Profit by Product Category\")\n",
        "plt.xlabel(\"Category\")\n",
        "plt.ylabel(\"Total Profit\")\n",
        "plt.xticks(rotation=0)\n",
        "plt.show()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 389
        },
        "id": "d9HT-rtd5aze",
        "outputId": "00df5c3f-a4fd-43eb-8bf9-00765e57a504"
      },
      "execution_count": 23,
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 800x500 with 1 Axes>"
            ],
            "image/png": "iVBORw0KGgoAAAANSUhEUgAAAtEAAAHWCAYAAACxJNUiAAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjEwLjAsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvlHJYcgAAAAlwSFlzAAAPYQAAD2EBqD+naQAAWV9JREFUeJzt3X98T/X///H7a2M/jG1+bfNiMfm5zI+QJlFZTaT3JCFFLEpTfovKbJWUQpTop6koeYdEDfnZmxmW5UcsRagMxbaQX9vz+0ffnY9Xm+zUtBdu18vldcnrPB/nnMc5dnLf2Xk95zDGGAEAAAAoMo+SbgAAAAC41BCiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogFc0c6ePasRI0YoNDRUHh4eiomJkSQ5HA4lJCT87e3edNNNatCgQfE06cYeeOAB1ahRo6TbAIB/HSEagNtJSkqSw+GwXj4+PqpTp44GDBiggwcPFuu+3nnnHb344ou6++67NXPmTA0ePLjQunXr1ikhIUFZWVnFuv9/6tzz5OHhIafTqdtuu02rVq0q6daKxd8976tWrdJdd92lkJAQeXl5KSgoSB07dtS8efNs93DixAklJCRcNucUQPEoVdINAMD5PP300woLC9PJkyf1v//9T9OmTdNnn32mbdu2qUyZMsWyjxUrVqhq1aqaNGmSy/Lff/9dpUr93/8i161bp8TERD3wwAMKDAwsln0Xl1tvvVU9e/aUMUZ79uzRa6+9pltuuUWLFy/W7bffXtLt/SN/57yPGTNGTz/9tGrXrq2HHnpI1atX16+//qrPPvtMnTt31qxZs3TvvfcWuYcTJ04oMTFR0h8/YQAAiRANwI3dfvvtatasmSTpwQcfVMWKFTVx4kR98skn6t69e6HrHD9+XH5+fkXex6FDhwoNZz4+Pn+r55JQp04d3Xfffdb7Tp06qWHDhnr55ZfPG6JPnjwpLy8veXhcXj+Q/O9//6unn35ad999t2bPnq3SpUtbY8OHD9eSJUt05syZEuzw4jpx4kSxfYMJ4K9dXv/3BHBZu+WWWyRJe/bskfTH87hly5bV999/r/bt26tcuXLq0aOHpD/C9NChQxUaGipvb2/VrVtXL730kowxkqQffvhBDodDK1eu1Pbt261HIvJ/ZH/uM9EJCQkaPny4JCksLMyq/eGHHy7Yc1pamlq2bClfX1+FhYVp+vTp1tixY8fk5+engQMHFljvxx9/lKenp8aNG2f7PEVERKhSpUrWeVq1apUcDoc+/PBDPfXUU6patarKlCmjnJwcSdLcuXPVtGlT+fr6qlKlSrrvvvv0008/FdjuggUL1KBBA/n4+KhBgwaaP39+gZr8ff350Yf8852UlOSyfOfOnbrnnntUuXJl+fr6qm7dunryyScl/b3zPnr0aFWoUEHvvPOOS4DOFx0drTvuuEOSdPr0acXHx6tp06YKCAiQn5+fbrzxRq1cudKl78qVK0uSEhMTrR7OfV5+586duvvuu1WhQgX5+PioWbNmWrhwYYF9b9myRW3atJGvr6+qVaumZ599VjNmzCj0mF577TVdc8018vb2ltPpVFxcXIFHWvKfu09LS1Pr1q1VpkwZPfHEE+rVq5cqVapU6DcLt912m+rWrXve8weg6LgTDeCS8f3330uSKlasaC07e/asoqOj1apVK7300ksqU6aMjDG68847tXLlSsXGxqpx48ZasmSJhg8frp9++kmTJk1S5cqV9d5772ns2LE6duyYFVbr169fYL933XWXvv32W33wwQeaNGmSKlWqJElWuDqfo0ePqn379rrnnnvUvXt3ffTRR+rfv7+8vLzUp08flS1bVp06ddKcOXM0ceJEeXp6Wut+8MEHMsZY3xTYcfToUR09elS1atVyWf7MM8/Iy8tLw4YN06lTp+Tl5aWkpCT17t1bzZs317hx43Tw4EFNnjxZa9eu1ebNm6279EuXLlXnzp0VHh6ucePG6ddff1Xv3r1VrVo12/3l27Jli2688UaVLl1a/fr1U40aNfT999/r008/1dixY22f9127dmnnzp3q06ePypUrd8H95+Tk6K233lL37t3Vt29f/fbbb3r77bcVHR2tDRs2qHHjxqpcubKmTZum/v37q1OnTrrrrrskSQ0bNpQkbd++XTfccIOqVq2qkSNHys/PTx999JFiYmL08ccfq1OnTpKkn376STfffLMcDodGjRolPz8/vfXWW/L29i7QV0JCghITExUVFaX+/fsrIyND06ZN08aNG7V27VqXbw5+/fVX3X777erWrZvuu+8+BQcHy8/PT++++66WLFlifcMgSZmZmVqxYoXGjBlTxL8hAH/JAICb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oGi4Ew3gstOxY0fdfPPNevLJJ/XDDz+oUaNGWrp0qT755BMNGjRIV199te1t5ofeJ598Ut26dVPp0qXVsWPHv/zFLk6nUy+88IJ++OEH1alTR3PmzFF6erreeOONAnMY33vvvRoxYoTmz5+v/v37FzrHcXErXbq0XnjhBfXu3Vtt2rRR9+7drSnuatSo4fIr0MeNG6cOHTqoVatW6tOnj44cOaJXXnlF11xzjY4dO2bVBQQEqEuXLnrllVfkcDh09dVXa9GiRdazweeaMmWKWrVqpWuvvVb9+vVTWFiYfvjhBy1evNgKm3bPe9euXbV161aNHTtWmzdvVvfu3a3fWJicnKzly5dr9uzZkqQ77rhD8+bNU6dOndShQwft2bNH06dPV3h4uMsx+fr6Kjw8XHPmzFGdOnVUoUIFNWjQQA0aNNDUqVPVqlUrRUREqG/fvqpZs6YOHjyolJQU/fjjj/r6668lSSNGjND777+vW2+9VY8++qg1xd1VV12lI0eOWHe7K1eurFGjRikxMVHt2rXTnXfeqYyMDL322mtq3ry5rSBcuXJltWvXTnPnzlVgYKCtAA6gCEp0bhAAKET+FHcbN278y7pevXoZPz+/Qsd+++03M3jwYON0Ok3p0qVN7dq1zYsvvugyfZoxRZ/izhhjnnnmGVO1alXj4eFxwWnX8re7adMmExkZaXx8fEz16tXNq6++et512rdvbySZdevWnf+gC+kzLi7uL2vyp52bO3duoeNz5swxTZo0Md7e3qZChQqmR48e1jSC5/r4449N/fr1jbe3twkPDzfz5s0zvXr1cpnizpg/poTr3LmzKVOmjClfvrx56KGHzLZt2wpMcWeMMdu2bTOdOnUygYGBxsfHx9StW9eMHj3apcbOec+3fPly85///McEBQWZUqVKmcqVK5uOHTuaTz75xKrJy8szzz33nKlevbrx9vY2TZo0MYsWLSr0mNatW2eaNm1qvLy8CnxtfP/996Znz54mJCTElC5d2lStWtXccccd5r///a/LNjZv3mxuvPFG4+3tbapVq2bGjRtnpkyZYiSZzMxMl9pXX33V1KtXz5QuXdoEBweb/v37m6NHj7rUnO9r91wfffSRkWT69et3wXMGwB6HMef8vAgAUGI6deqkrVu3FvrsLC5PgwYN0uuvv65jx465/LKd4vLJJ58oJiZGa9as0Y033ljs2weuZDwTDQBu4MCBA1q8eDFTkF3Gfv/9d5f3v/76q9577z21atXqogRoSXrzzTdVs2ZNtWrV6qJsH7iS8Uw0AJSgPXv2aO3atXrrrbdUunRpl1/OgstLZGSkbrrpJtWvX18HDx7U22+/rZycHI0ePbrY9/Xhhx9qy5YtWrx4sSZPnvy3f4ENgPMjRANACVq9erV69+6tq666SjNnzlRISEhJt4SLpH379vrvf/+rN954Qw6HQ9dee63efvtttW7dutj31b17d5UtW1axsbF65JFHin37ACSeiQYAAABs4ploAAAAwCZCNAAAAGATz0T/i/Ly8vTzzz+rXLlyfMgDAADADRlj9Ntvv8npdMrD4/z3mwnR/6Kff/5ZoaGhJd0GAAAALmD//v2qVq3aeccJ0f+icuXKSfrjL8Xf37+EuwEAAMCf5eTkKDQ01Mpt50OI/hflP8Lh7+9PiAYAAHBjF3r0lg8WAgAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhUqqQbAAAAKIpER2JJt4DzGGPGlHQL/zruRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANpVoiF6zZo06duwop9Mph8OhBQsWnLf24YcflsPh0Msvv+yy/MiRI+rRo4f8/f0VGBio2NhYHTt2zKVmy5YtuvHGG+Xj46PQ0FCNHz++wPbnzp2revXqycfHRxEREfrss89cxo0xio+PV5UqVeTr66uoqCjt2rXrbx87AAAALl0lGqKPHz+uRo0aaerUqX9ZN3/+fK1fv15Op7PAWI8ePbR9+3YtW7ZMixYt0po1a9SvXz9rPCcnR7fddpuqV6+utLQ0vfjii0pISNAbb7xh1axbt07du3dXbGysNm/erJiYGMXExGjbtm1Wzfjx4zVlyhRNnz5dqamp8vPzU3R0tE6ePFkMZwIAAACXEocxxpR0E5LkcDg0f/58xcTEuCz/6aef1KJFCy1ZskQdOnTQoEGDNGjQIEnSjh07FB4ero0bN6pZs2aSpOTkZLVv314//vijnE6npk2bpieffFKZmZny8vKSJI0cOVILFizQzp07JUldu3bV8ePHtWjRImu/119/vRo3bqzp06fLGCOn06mhQ4dq2LBhkqTs7GwFBwcrKSlJ3bp1K9Ix5uTkKCAgQNnZ2fL39/8npwsAgCtOoiOxpFvAeYwxY0q6hWJT1Lzm1s9E5+Xl6f7779fw4cN1zTXXFBhPSUlRYGCgFaAlKSoqSh4eHkpNTbVqWrdubQVoSYqOjlZGRoaOHj1q1URFRblsOzo6WikpKZKkPXv2KDMz06UmICBALVq0sGoKc+rUKeXk5Li8AAAAcOlz6xD9wgsvqFSpUnrssccKHc/MzFRQUJDLslKlSqlChQrKzMy0aoKDg11q8t9fqObc8XPXK6ymMOPGjVNAQID1Cg0N/cvjBQAAwKXBbUN0WlqaJk+erKSkJDkcjpJu528ZNWqUsrOzrdf+/ftLuiUAAAAUA7cN0V9++aUOHTqkq666SqVKlVKpUqW0d+9eDR06VDVq1JAkhYSE6NChQy7rnT17VkeOHFFISIhVc/DgQZea/PcXqjl3/Nz1CqspjLe3t/z9/V1eAAAAuPS5bYi+//77tWXLFqWnp1svp9Op4cOHa8mSJZKkyMhIZWVlKS0tzVpvxYoVysvLU4sWLayaNWvW6MyZM1bNsmXLVLduXZUvX96qWb58ucv+ly1bpsjISElSWFiYQkJCXGpycnKUmppq1QAAAODKUaokd37s2DF999131vs9e/YoPT1dFSpU0FVXXaWKFSu61JcuXVohISGqW7euJKl+/fpq166d+vbtq+nTp+vMmTMaMGCAunXrZk2Hd++99yoxMVGxsbF6/PHHtW3bNk2ePFmTJk2ytjtw4EC1adNGEyZMUIcOHfThhx9q06ZN1jR4DodDgwYN0rPPPqvatWsrLCxMo0ePltPpLDCbCAAAAC5/JRqiN23apJtvvtl6P2TIEElSr169lJSUVKRtzJo1SwMGDFDbtm3l4eGhzp07a8qUKdZ4QECAli5dqri4ODVt2lSVKlVSfHy8y1zSLVu21OzZs/XUU0/piSeeUO3atbVgwQI1aNDAqhkxYoSOHz+ufv36KSsrS61atVJycrJ8fHz+4VkAAADApcZt5om+EjBPNAAAfx/zRLsv5okGAAAAcEGEaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYVKqkGwCAK02iI7GkW8BfGGPGlHQLAC4B3IkGAAAAbCrREL1mzRp17NhRTqdTDodDCxYssMbOnDmjxx9/XBEREfLz85PT6VTPnj31888/u2zjyJEj6tGjh/z9/RUYGKjY2FgdO3bMpWbLli268cYb5ePjo9DQUI0fP75AL3PnzlW9evXk4+OjiIgIffbZZy7jxhjFx8erSpUq8vX1VVRUlHbt2lV8JwMAAACXjBIN0cePH1ejRo00derUAmMnTpzQV199pdGjR+urr77SvHnzlJGRoTvvvNOlrkePHtq+fbuWLVumRYsWac2aNerXr581npOTo9tuu03Vq1dXWlqaXnzxRSUkJOiNN96watatW6fu3bsrNjZWmzdvVkxMjGJiYrRt2zarZvz48ZoyZYqmT5+u1NRU+fn5KTo6WidPnrwIZwYAAADuzGGMMSXdhCQ5HA7Nnz9fMTEx563ZuHGjrrvuOu3du1dXXXWVduzYofDwcG3cuFHNmjWTJCUnJ6t9+/b68ccf5XQ6NW3aND355JPKzMyUl5eXJGnkyJFasGCBdu7cKUnq2rWrjh8/rkWLFln7uv7669W4cWNNnz5dxhg5nU4NHTpUw4YNkyRlZ2crODhYSUlJ6tatW5GOMScnRwEBAcrOzpa/v//fOU0ALgM8E+3eeCbafXHtuK/L6bopal67pJ6Jzs7OlsPhUGBgoCQpJSVFgYGBVoCWpKioKHl4eCg1NdWqad26tRWgJSk6OloZGRk6evSoVRMVFeWyr+joaKWkpEiS9uzZo8zMTJeagIAAtWjRwqopzKlTp5STk+PyAgAAwKXvkgnRJ0+e1OOPP67u3btb3xVkZmYqKCjIpa5UqVKqUKGCMjMzrZrg4GCXmvz3F6o5d/zc9QqrKcy4ceMUEBBgvUJDQ20dMwAAANzTJRGiz5w5o3vuuUfGGE2bNq2k2ymyUaNGKTs723rt37+/pFsCAABAMXD7eaLzA/TevXu1YsUKl2dTQkJCdOjQIZf6s2fP6siRIwoJCbFqDh486FKT//5CNeeO5y+rUqWKS03jxo3P27u3t7e8vb3tHC4AAAAuAW59Jzo/QO/atUtffPGFKlas6DIeGRmprKwspaWlWctWrFihvLw8tWjRwqpZs2aNzpw5Y9UsW7ZMdevWVfny5a2a5cuXu2x72bJlioyMlCSFhYUpJCTEpSYnJ0epqalWDQAAAK4cJRqijx07pvT0dKWnp0v64wN86enp2rdvn86cOaO7775bmzZt0qxZs5Sbm6vMzExlZmbq9OnTkqT69eurXbt26tu3rzZs2KC1a9dqwIAB6tatm5xOpyTp3nvvlZeXl2JjY7V9+3bNmTNHkydP1pAhQ6w+Bg4cqOTkZE2YMEE7d+5UQkKCNm3apAEDBkj6Y+aQQYMG6dlnn9XChQu1detW9ezZU06n8y9nEwEAAMDlqUQf59i0aZNuvvlm631+sO3Vq5cSEhK0cOFCSSrwyMTKlSt10003SZJmzZqlAQMGqG3btvLw8FDnzp01ZcoUqzYgIEBLly5VXFycmjZtqkqVKik+Pt5lLumWLVtq9uzZeuqpp/TEE0+odu3aWrBggRo0aGDVjBgxQsePH1e/fv2UlZWlVq1aKTk5WT4+PsV9WgAAAODm3Gae6CsB80QDkJjr1t1dTvPdXm64dtzX5XTdXJbzRAMAAADugBANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYFOJhug1a9aoY8eOcjqdcjgcWrBggcu4MUbx8fGqUqWKfH19FRUVpV27drnUHDlyRD169JC/v78CAwMVGxurY8eOudRs2bJFN954o3x8fBQaGqrx48cX6GXu3LmqV6+efHx8FBERoc8++8x2LwAAALgylGiIPn78uBo1aqSpU6cWOj5+/HhNmTJF06dPV2pqqvz8/BQdHa2TJ09aNT169ND27du1bNkyLVq0SGvWrFG/fv2s8ZycHN12222qXr260tLS9OKLLyohIUFvvPGGVbNu3Tp1795dsbGx2rx5s2JiYhQTE6Nt27bZ6gUAAABXBocxxpR0E5LkcDg0f/58xcTESPrjzq/T6dTQoUM1bNgwSVJ2draCg4OVlJSkbt26aceOHQoPD9fGjRvVrFkzSVJycrLat2+vH3/8UU6nU9OmTdOTTz6pzMxMeXl5SZJGjhypBQsWaOfOnZKkrl276vjx41q0aJHVz/XXX6/GjRtr+vTpReqlKHJychQQEKDs7Gz5+/sXy3kDcOlJdCSWdAv4C2PMmJJuAefBteO+Lqfrpqh5zW2fid6zZ48yMzMVFRVlLQsICFCLFi2UkpIiSUpJSVFgYKAVoCUpKipKHh4eSk1NtWpat25tBWhJio6OVkZGho4ePWrVnLuf/Jr8/RSll8KcOnVKOTk5Li8AAABc+tw2RGdmZkqSgoODXZYHBwdbY5mZmQoKCnIZL1WqlCpUqOBSU9g2zt3H+WrOHb9QL4UZN26cAgICrFdoaOgFjhoAAACXArcN0ZeDUaNGKTs723rt37+/pFsCAABAMXDbEB0SEiJJOnjwoMvygwcPWmMhISE6dOiQy/jZs2d15MgRl5rCtnHuPs5Xc+74hXopjLe3t/z9/V1eAAAAuPS5bYgOCwtTSEiIli9fbi3LyclRamqqIiMjJUmRkZHKyspSWlqaVbNixQrl5eWpRYsWVs2aNWt05swZq2bZsmWqW7euypcvb9Wcu5/8mvz9FKUXAAAAXDlKNEQfO3ZM6enpSk9Pl/THB/jS09O1b98+ORwODRo0SM8++6wWLlyorVu3qmfPnnI6ndYMHvXr11e7du3Ut29fbdiwQWvXrtWAAQPUrVs3OZ1OSdK9994rLy8vxcbGavv27ZozZ44mT56sIUOGWH0MHDhQycnJmjBhgnbu3KmEhARt2rRJAwYMkKQi9QIAAIArR6mS3PmmTZt08803W+/zg22vXr2UlJSkESNG6Pjx4+rXr5+ysrLUqlUrJScny8fHx1pn1qxZGjBggNq2bSsPDw917txZU6ZMscYDAgK0dOlSxcXFqWnTpqpUqZLi4+Nd5pJu2bKlZs+eraeeekpPPPGEateurQULFqhBgwZWTVF6AQAAwJXBbeaJvhIwTzQAiblu3d3lNN/t5YZrx31dTtfNJT9PNAAAAOCuCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJtsh+h9+/bJGFNguTFG+/btK5amAAAAAHdmO0SHhYXp8OHDBZYfOXJEYWFhxdIUAAAA4M5sh2hjjBwOR4Hlx44dk4+PT7E0BQAAALizUkUtHDJkiCTJ4XBo9OjRKlOmjDWWm5ur1NRUNW7cuNgbBAAAANxNkUP05s2bJf1xJ3rr1q3y8vKyxry8vNSoUSMNGzas+DsEAAAA3EyRQ/TKlSslSb1799bkyZPl7+9/0ZoCAAAA3FmRQ3S+GTNmXIw+AAAAgEtGkUL0XXfdpaSkJPn7++uuu+76y9p58+YVS2MAAACAuypSiA4ICLBm5PD39y90dg4AAADgSlGkEN2pUydr+rqkpKSL2Q8AAADg9oo0T3SnTp2UlZUlSfL09NShQ4cuZk8AAACAWytSiK5cubLWr18v6fy/bAUAAAC4UhTpcY6HH35Y//nPf+RwOORwOBQSEnLe2tzc3GJrDgAAAHBHRQrRCQkJ6tatm7777jvdeeedmjFjhgIDAy9yawAAAIB7KvI80fXq1VO9evU0ZswYdenSxeXXfgMAAABXEtu/bGXMmDGSpMOHDysjI0OSVLduXVWuXLl4OwMAAADcVJE+WHiuEydOqE+fPnI6nWrdurVat24tp9Op2NhYnThx4mL0CAAAALgV2yF68ODBWr16tRYuXKisrCxlZWXpk08+0erVqzV06NCL0SMAAADgVmw/zvHxxx/rv//9r2666SZrWfv27eXr66t77rlH06ZNK87+AAAAALfztx7nCA4OLrA8KCiIxzkAAABwRbAdoiMjIzVmzBidPHnSWvb7778rMTFRkZGRxdocAAAA4I5sP87x8ssvq127dqpWrZoaNWokSfr666/l4+OjJUuWFHuDAAAAgLuxfSc6IiJCu3bt0rhx49S4cWM1btxYzz//vHbt2qVrrrmmWJvLzc3V6NGjFRYWJl9fX1199dV65plnZIyxaowxio+PV5UqVeTr66uoqCjt2rXLZTtHjhxRjx495O/vr8DAQMXGxurYsWMuNVu2bNGNN94oHx8fhYaGavz48QX6mTt3rurVqycfHx9FRETos88+K9bjBQAAwKXB1p3oM2fOqF69elq0aJH69u17sXqyvPDCC5o2bZpmzpypa665Rps2bVLv3r0VEBCgxx57TJI0fvx4TZkyRTNnzlRYWJhGjx6t6OhoffPNN/Lx8ZEk9ejRQwcOHNCyZct05swZ9e7dW/369dPs2bMlSTk5ObrtttsUFRWl6dOna+vWrerTp48CAwPVr18/SdK6devUvXt3jRs3TnfccYdmz56tmJgYffXVV2rQoMFFPxcAAABwHw5z7m3dIqhataq++OIL1a9f/2L1ZLnjjjsUHByst99+21rWuXNn+fr66v3335cxRk6nU0OHDtWwYcMkSdnZ2QoODlZSUpK6deumHTt2KDw8XBs3blSzZs0kScnJyWrfvr1+/PFHOZ1OTZs2TU8++aQyMzPl5eUlSRo5cqQWLFignTt3SpK6du2q48ePa9GiRVYv119/vRo3bqzp06cX6XhycnIUEBCg7Oxs+fv7F8s5AnDpSXQklnQL+AtjzJiSbgHnwbXjvi6n66aoec324xxxcXF64YUXdPbs2X/UYFG0bNlSy5cv17fffivpj2ev//e//+n222+XJO3Zs0eZmZmKioqy1gkICFCLFi2UkpIiSUpJSVFgYKAVoCUpKipKHh4eSk1NtWpat25tBWhJio6OVkZGho4ePWrVnLuf/Jr8/RTm1KlTysnJcXkBAADg0mf7g4UbN27U8uXLtXTpUkVERMjPz89lfN68ecXW3MiRI5WTk6N69erJ09NTubm5Gjt2rHr06CFJyszMlKQCU+4FBwdbY5mZmQoKCnIZL1WqlCpUqOBSExYWVmAb+WPly5dXZmbmX+6nMOPGjVNiIt81AwAAXG5sh+jAwEB17tz5YvRSwEcffaRZs2Zp9uzZuuaaa5Senq5BgwbJ6XSqV69e/0oP/8SoUaM0ZMgQ631OTo5CQ0NLsCMAAAAUB9shesaMGRejj0INHz5cI0eOVLdu3ST9MTPI3r17NW7cOPXq1UshISGSpIMHD6pKlSrWegcPHlTjxo0lSSEhITp06JDLds+ePasjR45Y64eEhOjgwYMuNfnvL1STP14Yb29veXt72z1sAAAAuLkiPxOdl5enF154QTfccIOaN2+ukSNH6vfff7+YvenEiRPy8HBt0dPTU3l5eZKksLAwhYSEaPny5dZ4Tk6OUlNTrV/8EhkZqaysLKWlpVk1K1asUF5enlq0aGHVrFmzRmfOnLFqli1bprp166p8+fJWzbn7ya/hF8wAAABceYocoseOHasnnnhCZcuWVdWqVTV58mTFxcVdzN7UsWNHjR07VosXL9YPP/yg+fPna+LEierUqZMkyeFwaNCgQXr22We1cOFCbd26VT179pTT6VRMTIwkqX79+mrXrp369u2rDRs2aO3atRowYIC6desmp9MpSbr33nvl5eWl2NhYbd++XXPmzNHkyZNdHsUYOHCgkpOTNWHCBO3cuVMJCQnatGmTBgwYcFHPAQAAANxPkR/nePfdd/Xaa6/poYcekiR98cUX6tChg956660Cd4uLyyuvvKLRo0frkUce0aFDh+R0OvXQQw8pPj7eqhkxYoSOHz+ufv36KSsrS61atVJycrI1R7QkzZo1SwMGDFDbtm3l4eGhzp07a8qUKdZ4QECAli5dqri4ODVt2lSVKlVSfHy8NUe09MdMIbNnz9ZTTz2lJ554QrVr19aCBQuYIxoAAOAKVOR5or29vfXdd9+5fDDOx8dH3333napVq3bRGrycME80AIm5bt3d5TTf7eWGa8d9XU7XTbHPE3327FmXu7uSVLp0aZfniAEAAIArQZEf5zDG6IEHHnCZbeLkyZN6+OGHXeaKLs55ogEAAAB3VOQQXdi8zPfdd1+xNgMAAABcCoocov/N+aEBAAAAd3ZxptUAAAAALmOEaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhUpNk5Fi5cWOQN3nnnnX+7GQAAAOBSUKQQHRMTU6SNORwO5ebm/pN+AAAAALdXpBCdl5d3sfsAAAAALhk8Ew0AAADYVOTfWHiu48ePa/Xq1dq3b59Onz7tMvbYY48VS2MAAACAu7Idojdv3qz27dvrxIkTOn78uCpUqKBffvlFZcqUUVBQECEaAAAAlz3bj3MMHjxYHTt21NGjR+Xr66v169dr7969atq0qV566aWL0SMAAADgVmyH6PT0dA0dOlQeHh7y9PTUqVOnFBoaqvHjx+uJJ564GD0CAAAAbsV2iC5durQ8PP5YLSgoSPv27ZMkBQQEaP/+/cXbHQAAAOCGbD8T3aRJE23cuFG1a9dWmzZtFB8fr19++UXvvfeeGjRocDF6BAAAANyK7TvRzz33nKpUqSJJGjt2rMqXL6/+/fvr8OHDev3114u9QQAAAMDd2L4T3axZM+vPQUFBSk5OLtaGAAAAAHdn+070LbfcoqysrALLc3JydMsttxRHTwAAAIBbsx2iV61aVeAXrEjSyZMn9eWXXxZLUwAAAIA7K/LjHFu2bLH+/M033ygzM9N6n5ubq+TkZFWtWrV4uwMAAADcUJFDdOPGjeVwOORwOAp9bMPX11evvPJKsTYHAAAAuKMih+g9e/bIGKOaNWtqw4YNqly5sjXm5eWloKAgeXp6XpQmAQAAAHdS5BBdvXp1SVJeXt5FawYAAAC4FNie4k6Svv/+e7388svasWOHJCk8PFwDBw7U1VdfXazNAQAAAO7I9uwcS5YsUXh4uDZs2KCGDRuqYcOGSk1N1TXXXKNly5ZdjB4BAAAAt2L7TvTIkSM1ePBgPf/88wWWP/7447r11luLrTkAAADAHdm+E71jxw7FxsYWWN6nTx998803xdIUAAAA4M5sh+jKlSsrPT29wPL09HQFBQUVR08AAACAWyvy4xxPP/20hg0bpr59+6pfv37avXu3WrZsKUlau3atXnjhBQ0ZMuSiNQoAAAC4iyKH6MTERD388MMaPXq0ypUrpwkTJmjUqFGSJKfTqYSEBD322GMXrVEAAADAXRQ5RBtjJEkOh0ODBw/W4MGD9dtvv0mSypUrd3G6AwAAANyQrdk5HA6Hy3vCMwAAAK5EtkJ0nTp1CgTpPzty5Mg/aggAAABwd7ZCdGJiogICAi5WLwAAAMAlwVaI7tatG9PYAQAA4IpX5HmiL/QYBwAAAHClKHKIzp+d49/2008/6b777lPFihXl6+uriIgIbdq0yaWv+Ph4ValSRb6+voqKitKuXbtctnHkyBH16NFD/v7+CgwMVGxsrI4dO+ZSs2XLFt14443y8fFRaGioxo8fX6CXuXPnql69evLx8VFERIQ+++yzi3PQAAAAcGtFDtF5eXn/+qMcR48e1Q033KDSpUvr888/1zfffKMJEyaofPnyVs348eM1ZcoUTZ8+XampqfLz81N0dLROnjxp1fTo0UPbt2/XsmXLtGjRIq1Zs0b9+vWzxnNycnTbbbepevXqSktL04svvqiEhAS98cYbVs26devUvXt3xcbGavPmzYqJiVFMTIy2bdv275wMAAAAuA2HKalbzEUwcuRIrV27Vl9++WWh48YYOZ1ODR06VMOGDZMkZWdnKzg4WElJSerWrZt27Nih8PBwbdy4Uc2aNZMkJScnq3379vrxxx/ldDo1bdo0Pfnkk8rMzJSXl5e17wULFmjnzp2SpK5du+r48eNatGiRtf/rr79ejRs31vTp0wvt79SpUzp16pT1PicnR6GhocrOzpa/v/8/P0EALkmJjsSSbgF/YYwZU9It4Dy4dtzX5XTd5OTkKCAg4IJ5rch3okvCwoUL1axZM3Xp0kVBQUFq0qSJ3nzzTWt8z549yszMVFRUlLUsICBALVq0UEpKiiQpJSVFgYGBVoCWpKioKHl4eCg1NdWqad26tRWgJSk6OloZGRk6evSoVXPufvJr8vdTmHHjxikgIMB6hYaG/oOzAQAAAHfh1iF69+7dmjZtmmrXrq0lS5aof//+euyxxzRz5kxJUmZmpiQpODjYZb3g4GBrLDMzs8BjKKVKlVKFChVcagrbxrn7OF9N/nhhRo0apezsbOu1f/9+W8cPAAAA92Rrirt/W15enpo1a6bnnntOktSkSRNt27ZN06dPV69evUq4uwvz9vaWt7d3SbcBAACAYubWd6KrVKmi8PBwl2X169fXvn37JEkhISGSpIMHD7rUHDx40BoLCQnRoUOHXMbPnj2rI0eOuNQUto1z93G+mvxxAAAAXDncOkTfcMMNysjIcFn27bffqnr16pKksLAwhYSEaPny5dZ4Tk6OUlNTFRkZKUmKjIxUVlaW0tLSrJoVK1YoLy9PLVq0sGrWrFmjM2fOWDXLli1T3bp1rZlAIiMjXfaTX5O/HwAAAFw53DpEDx48WOvXr9dzzz2n7777TrNnz9Ybb7yhuLg4SX/8AphBgwbp2Wef1cKFC7V161b17NlTTqdTMTExkv64c92uXTv17dtXGzZs0Nq1azVgwAB169ZNTqdTknTvvffKy8tLsbGx2r59u+bMmaPJkydryJAhVi8DBw5UcnKyJkyYoJ07dyohIUGbNm3SgAED/vXzAgAAgJLl1s9EN2/eXPPnz9eoUaP09NNPKywsTC+//LJ69Ohh1YwYMULHjx9Xv379lJWVpVatWik5OVk+Pj5WzaxZszRgwAC1bdtWHh4e6ty5s6ZMmWKNBwQEaOnSpYqLi1PTpk1VqVIlxcfHu8wl3bJlS82ePVtPPfWUnnjiCdWuXVsLFixQgwYN/p2TAQAAALfh1vNEX26KOu8ggMsbc926t8tpvtvLDdeO+7qcrpvLYp5oAAAAwB0RogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANh0SYXo559/Xg6HQ4MGDbKWnTx5UnFxcapYsaLKli2rzp076+DBgy7r7du3Tx06dFCZMmUUFBSk4cOH6+zZsy41q1at0rXXXitvb2/VqlVLSUlJBfY/depU1ahRQz4+PmrRooU2bNhwMQ4TAAAAbu6SCdEbN27U66+/roYNG7osHzx4sD799FPNnTtXq1ev1s8//6y77rrLGs/NzVWHDh10+vRprVu3TjNnzlRSUpLi4+Otmj179qhDhw66+eablZ6erkGDBunBBx/UkiVLrJo5c+ZoyJAhGjNmjL766is1atRI0dHROnTo0MU/eAAAALiVSyJEHzt2TD169NCbb76p8uXLW8uzs7P19ttva+LEibrlllvUtGlTzZgxQ+vWrdP69eslSUuXLtU333yj999/X40bN9btt9+uZ555RlOnTtXp06clSdOnT1dYWJgmTJig+vXra8CAAbr77rs1adIka18TJ05U37591bt3b4WHh2v69OkqU6aM3nnnnX/3ZAAAAKDEXRIhOi4uTh06dFBUVJTL8rS0NJ05c8Zleb169XTVVVcpJSVFkpSSkqKIiAgFBwdbNdHR0crJydH27dutmj9vOzo62trG6dOnlZaW5lLj4eGhqKgoq6Ywp06dUk5OjssLAAAAl75SJd3AhXz44Yf66quvtHHjxgJjmZmZ8vLyUmBgoMvy4OBgZWZmWjXnBuj88fyxv6rJycnR77//rqNHjyo3N7fQmp07d56393HjxikxMbFoBwoAAIBLhlvfid6/f78GDhyoWbNmycfHp6TbsW3UqFHKzs62Xvv37y/plgAAAFAM3DpEp6Wl6dChQ7r22mtVqlQplSpVSqtXr9aUKVNUqlQpBQcH6/Tp08rKynJZ7+DBgwoJCZEkhYSEFJitI//9hWr8/f3l6+urSpUqydPTs9Ca/G0UxtvbW/7+/i4vAAAAXPrcOkS3bdtWW7duVXp6uvVq1qyZevToYf25dOnSWr58ubVORkaG9u3bp8jISElSZGSktm7d6jKLxrJly+Tv76/w8HCr5txt5Nfkb8PLy0tNmzZ1qcnLy9Py5cutGgAAAFw53PqZ6HLlyqlBgwYuy/z8/FSxYkVreWxsrIYMGaIKFSrI399fjz76qCIjI3X99ddLkm677TaFh4fr/vvv1/jx45WZmamnnnpKcXFx8vb2liQ9/PDDevXVVzVixAj16dNHK1as0EcffaTFixdb+x0yZIh69eqlZs2a6brrrtPLL7+s48ePq3fv3v/S2QAAAIC7cOsQXRSTJk2Sh4eHOnfurFOnTik6OlqvvfaaNe7p6alFixapf//+ioyMlJ+fn3r16qWnn37aqgkLC9PixYs1ePBgTZ48WdWqVdNbb72l6Ohoq6Zr1646fPiw4uPjlZmZqcaNGys5ObnAhw0BAABw+XMYY0xJN3GlyMnJUUBAgLKzs3k+GriCJTqYtcedjTFjSroFnAfXjvu6nK6bouY1t34mGgAAAHBHhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2uXWIHjdunJo3b65y5copKChIMTExysjIcKk5efKk4uLiVLFiRZUtW1adO3fWwYMHXWr27dunDh06qEyZMgoKCtLw4cN19uxZl5pVq1bp2muvlbe3t2rVqqWkpKQC/UydOlU1atSQj4+PWrRooQ0bNhT7MQMAAMD9uXWIXr16teLi4rR+/XotW7ZMZ86c0W233abjx49bNYMHD9ann36quXPnavXq1fr555911113WeO5ubnq0KGDTp8+rXXr1mnmzJlKSkpSfHy8VbNnzx516NBBN998s9LT0zVo0CA9+OCDWrJkiVUzZ84cDRkyRGPGjNFXX32lRo0aKTo6WocOHfp3TgYAAADchsMYY0q6iaI6fPiwgoKCtHr1arVu3VrZ2dmqXLmyZs+erbvvvluStHPnTtWvX18pKSm6/vrr9fnnn+uOO+7Qzz//rODgYEnS9OnT9fjjj+vw4cPy8vLS448/rsWLF2vbtm3Wvrp166asrCwlJydLklq0aKHmzZvr1VdflSTl5eUpNDRUjz76qEaOHFmk/nNychQQEKDs7Gz5+/sX56kBcAlJdCSWdAv4C2PMmJJuAefBteO+Lqfrpqh5za3vRP9Zdna2JKlChQqSpLS0NJ05c0ZRUVFWTb169XTVVVcpJSVFkpSSkqKIiAgrQEtSdHS0cnJytH37dqvm3G3k1+Rv4/Tp00pLS3Op8fDwUFRUlFVTmFOnTiknJ8flBQAAgEvfJROi8/LyNGjQIN1www1q0KCBJCkzM1NeXl4KDAx0qQ0ODlZmZqZVc26Azh/PH/urmpycHP3+++/65ZdflJubW2hN/jYKM27cOAUEBFiv0NBQ+wcOAAAAt3PJhOi4uDht27ZNH374YUm3UmSjRo1Sdna29dq/f39JtwQAAIBiUKqkGyiKAQMGaNGiRVqzZo2qVatmLQ8JCdHp06eVlZXlcjf64MGDCgkJsWr+PItG/uwd59b8eUaPgwcPyt/fX76+vvL09JSnp2ehNfnbKIy3t7e8vb3tHzAAAADcmlvfiTbGaMCAAZo/f75WrFihsLAwl/GmTZuqdOnSWr58ubUsIyND+/btU2RkpCQpMjJSW7dudZlFY9myZfL391d4eLhVc+428mvyt+Hl5aWmTZu61OTl5Wn58uVWDQAAAK4cbn0nOi4uTrNnz9Ynn3yicuXKWc8fBwQEyNfXVwEBAYqNjdWQIUNUoUIF+fv769FHH1VkZKSuv/56SdJtt92m8PBw3X///Ro/frwyMzP11FNPKS4uzrpL/PDDD+vVV1/ViBEj1KdPH61YsUIfffSRFi9ebPUyZMgQ9erVS82aNdN1112nl19+WcePH1fv3r3//RPjRviktPu6nD4pDQCAu3HrED1t2jRJ0k033eSyfMaMGXrggQckSZMmTZKHh4c6d+6sU6dOKTo6Wq+99ppV6+npqUWLFql///6KjIyUn5+fevXqpaefftqqCQsL0+LFizV48GBNnjxZ1apV01tvvaXo6GirpmvXrjp8+LDi4+OVmZmpxo0bKzk5ucCHDQEAAHD5u6Tmib7UXY7zRHMn2n1xJ9p9cd24N64d98W1474up+vmspwnGgAAAHAHhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRAAAAgE2EaAAAAMAmQjQAAABgEyEaAAAAsIkQDQAAANhEiAYAAABsIkQDAAAANhGiAQAAAJsI0QAAAIBNhGgAAADAJkI0AAAAYBMhGgAAALCJEA0AAADYRIgGAAAAbCJEAwAAADYRogEAAACbCNEAAACATYRoAAAAwCZCNAAAAGATIRoAAACwiRANAAAA2ESIBgAAAGwiRAMAAAA2EaIBAAAAmwjRNk2dOlU1atSQj4+PWrRooQ0bNpR0SwAAAPiXEaJtmDNnjoYMGaIxY8boq6++UqNGjRQdHa1Dhw6VdGsAAAD4FxGibZg4caL69u2r3r17Kzw8XNOnT1eZMmX0zjvvlHRrAAAA+BeVKukGLhWnT59WWlqaRo0aZS3z8PBQVFSUUlJSCl3n1KlTOnXqlPU+OztbkpSTk3Nxm/0XndTJkm4B53E5fZ1dbrhu3BvXjvvi2nFfl9N1k38sxpi/rCNEF9Evv/yi3NxcBQcHuywPDg7Wzp07C11n3LhxSkxMLLA8NDT0ovQInOv5gOdLugXgksS1A9h3OV43v/32mwICAs47Toi+iEaNGqUhQ4ZY7/Py8nTkyBFVrFhRDoejBDvDn+Xk5Cg0NFT79++Xv79/SbcDXDK4doC/h2vHfRlj9Ntvv8npdP5lHSG6iCpVqiRPT08dPHjQZfnBgwcVEhJS6Dre3t7y9vZ2WRYYGHixWkQx8Pf3539mwN/AtQP8PVw77umv7kDn44OFReTl5aWmTZtq+fLl1rK8vDwtX75ckZGRJdgZAAAA/m3cibZhyJAh6tWrl5o1a6brrrtOL7/8so4fP67evXuXdGsAAAD4FxGibejatasOHz6s+Ph4ZWZmqnHjxkpOTi7wYUNcery9vTVmzJgCj98A+GtcO8Dfw7Vz6XOYC83fAQAAAMAFz0QDAAAANhGiAQAAAJsI0QAAAIBNhGhAUkJCgho3blzSbQCFOnHihDp37ix/f385HA5lZWUVuqxGjRp6+eWXS7rdf8WqVaus45akpKQk5uHHv+7f+reDf6PcEyEabueBBx6Qw+Eo8Pruu+8u2j6HDRvmMgf4Aw88oJiYmIu2P0CS9u/frz59+sjpdMrLy0vVq1fXwIED9euvv7rUzZw5U19++aXWrVunAwcOKCAgoNBlGzduVL9+/S5av7m5uXr++edVr149+fr6qkKFCmrRooXeeuuti7bPouratau+/fbbkm4Dbqiwf0/OfSUkJJR0i7hEMcUd3FK7du00Y8YMl2WVK1e2vZ3Tp0/Ly8vrgnVly5ZV2bJlbW//QnJzc+VwOOThwfercLV7925FRkaqTp06+uCDDxQWFqbt27dr+PDh+vzzz7V+/XpVqFBBkvT999+rfv36atCggbV+Ycv+zjViR2Jiol5//XW9+uqratasmXJycrRp0yYdPXr0ou63KHx9feXr61vSbcANHThwwPrznDlzFB8fr4yMDGvZxfh/P64QBnAzvXr1Mv/5z3+KtHzgwIGmTZs21vs2bdqYuLg4M3DgQFOxYkVz0003mZUrVxpJ5osvvjBNmzY1vr6+JjIy0uzcudNab8yYMaZRo0bWnyW5vFauXGlt5+jRo9Z6mzdvNpLMnj17jDHGzJgxwwQEBJhPPvnE1K9f33h6epo9e/aYkydPmqFDhxqn02nKlCljrrvuOrNy5criOWG4JLVr185Uq1bNnDhxwmX5gQMHTJkyZczDDz9sjPnja/rcr8U2bdoUuswYY6pXr24mTZpkbevo0aOmX79+JigoyHh7e5trrrnGfPrpp9b4l19+aVq1amV8fHxMtWrVzKOPPmqOHTt23p4bNWpkEhIS/vK4/txD/npjxoyx3ksyr732mmnXrp3x8fExYWFhZu7cudb4nj17jCTzwQcfmMjISKv3VatWWTV/vh7zr71zLViwwDRp0sR4e3ubsLAwk5CQYM6cOWOMMSYvL8+MGTPGhIaGGi8vL1OlShXz6KOP/uWx4dJX2NfJm2++aerVq2e8vb1N3bp1zdSpU13G9+/fb7p162bKly9vypQpY5o2bWrWr19vjPm/fzveffddU716dePv72+6du1qcnJyrPXbtGljHn30UTN8+HBTvnx5Exwc7HI9GGPM3r17zZ133mn8/PxMuXLlTJcuXUxmZqY1fu6/UcYYk5ubaxITE03VqlWNl5eXadSokfn8889dtrl27VrTqFEj4+3tbZo2bWrmz59vJJnNmzebvLw8c/XVV5sXX3zRZZ38f9N27dpl99Rekbg9hsvOzJkz5eXlpbVr12r69OnW8ieffFITJkzQpk2bVKpUKfXp06fQ9YcNG6Z77rlH7dq104EDB3TgwAG1bNmyyPs/ceKEXnjhBb311lvavn27goKCNGDAAKWkpOjDDz/Uli1b1KVLF7Vr1067du36x8eLS8+RI0e0ZMkSPfLIIwXunoaEhKhHjx6aM2eOjDGaN2+e+vbtq8jISB04cEDz5s0rdNmf5eXl6fbbb9fatWv1/vvv65tvvtHzzz8vT09PSX/cyW7Xrp06d+6sLVu2aM6cOfrf//6nAQMGnLfvkJAQrVixQocPH/7H52D06NHq3Lmzvv76a/Xo0UPdunXTjh07XGqGDx+uoUOHavPmzYqMjFTHjh0LPOpyPl9++aV69uypgQMH6ptvvtHrr7+upKQkjR07VpL08ccfa9KkSXr99de1a9cuLViwQBEREf/4uHBpmTVrluLj4zV27Fjt2LFDzz33nEaPHq2ZM2dKko4dO6Y2bdrop59+0sKFC/X1119rxIgRysvLs7bx/fffa8GCBVq0aJEWLVqk1atX6/nnn3fZz8yZM+Xn56fU1FSNHz9eTz/9tJYtWybpj2v1P//5j44cOaLVq1dr2bJl2r17t7p27XrevidPnqwJEybopZde0pYtWxQdHa0777zT+jclJydHHTt2VEREhL766is988wzevzxx631HQ6H+vTpU+AnvjNmzFDr1q1Vq1atf3ZirxQlneKBP+vVq5fx9PQ0fn5+1uvuu+8u8p3oJk2auNSceyc63+LFi40k8/vvvxtjCn6XX9i+inonWpJJT0+3avbu3Ws8PT3NTz/95LK9tm3bmlGjRhXxrOBysn79eiPJzJ8/v9DxiRMnGknm4MGDxpiCX+fnW3buXeAlS5YYDw8Pk5GRUeg+YmNjTb9+/VyWffnll8bDw8O6Lv5s+/btpn79+sbDw8NERESYhx56yHz22Wfn7SFfYXei8++052vRooXp37+/Meb/7kQ///zz1viZM2dMtWrVzAsvvGCMufCd6LZt25rnnnvOZR/vvfeeqVKlijHGmAkTJpg6deqY06dPF3qsuDz9+evk6quvNrNnz3apeeaZZ0xkZKQxxpjXX3/dlCtXzvz666+Fbm/MmDGmTJkyLneehw8fblq0aGG9b9OmjWnVqpXLes2bNzePP/64McaYpUuXGk9PT7Nv3z5rfPv27UaS2bBhg7Wfc/+NcjqdZuzYsQW2+cgjjxhjjJk2bZqpWLGiy7X85ptvWneijTHmp59+Mp6eniY1NdUYY8zp06dNpUqVTFJSUqHHioK4Ew23dPPNNys9Pd16TZkypcjrNm3atNDlDRs2tP5cpUoVSdKhQ4f+WaOF8PLyctnX1q1blZubqzp16ljPXpctW1arV6/W999/X+z7x6XDXMRfGJuenq5q1aqpTp06hY5//fXXSkpKcvmajI6OVl5envbs2VPoOuHh4dq2bZvWr1+vPn366NChQ+rYsaMefPBB2/1FRkYWeP/nO9Hn1pQqVUrNmjUrUHM+X3/9tZ5++mmX4+vbt68OHDigEydOqEuXLvr9999Vs2ZN9e3bV/Pnz9fZs2dtHwcuXcePH9f333+v2NhYl6+TZ5991vp/c3p6upo0aWJ9PqEwNWrUULly5az3VapUKfBvy7n/Jvy5ZseOHQoNDVVoaKg1Hh4ersDAwEK/3nNycvTzzz/rhhtucFl+ww03WPUZGRlq2LChfHx8rPHrrrvOpd7pdKpDhw565513JEmffvqpTp06pS5dupz3WOGKDxbCLfn5+RX4cZKHh0eB0HHmzJlC1y1M6dKlrT87HA5JcvmR3IXkfzjw3B4K27+vr6+1femPHwd6enoqLS3N+lF6Pj7QcmWqVauWHA6HduzYoU6dOhUY37Fjh8qXL/+PPih4oQ/ZHTt2TA899JAee+yxAmNXXXXVedfz8PBQ8+bN1bx5cw0aNEjvv/++7r//fj355JMKCwsr8nV6sR07dkyJiYm66667Coz5+PgoNDRUGRkZ+uKLL7Rs2TI98sgjevHFF7V69WqX/1fg8nXs2DFJ0ptvvqkWLVq4jOX/v7ooH1b989eLw+Eo8G9LUWpKwoMPPqj7779fkyZN0owZM9S1a1eVKVOmpNu6ZHAnGpeMypUru3zKWvrjLsHF4OXlpdzc3AL7l1w/6V2U/Tdp0kS5ubk6dOiQatWq5fIKCQkp1r5xaahYsaJuvfVWvfbaa/r9999dxjIzMzVr1ix17drV5Zsxuxo2bKgff/zxvNO+XXvttfrmm28KfE3WqlWrSDPa5AsPD5f0x109qeB1mpOTU+id7fXr1xd4X79+/fPWnD17VmlpaQVqzufaa69VRkZGoceX/w2xr6+vOnbsqClTpmjVqlVKSUnR1q1bi7R9XPqCg4PldDq1e/fuAl8jYWFhkv64jtLT03XkyJGL1kf9+vW1f/9+7d+/31r2zTffKCsry7q+zuXv7y+n06m1a9e6LF+7dq1VX7duXW3dulWnTp2yxjdu3FhgW+3bt5efn5+mTZum5OTk835WCIUjROOSccstt2jTpk169913tWvXLo0ZM0bbtm27KPuqUaOGtmzZooyMDP3yyy86c+aMatWqpdDQUCUkJGjXrl1avHixJkyYcMFt1alTRz169FDPnj01b9487dmzRxs2bNC4ceO0ePHii9I/3N+rr76qU6dOKTo6WmvWrNH+/fuVnJysW2+9VVWrVrU+APd3tWnTRq1bt1bnzp21bNky7dmzR59//rmSk5MlSY8//rjWrVunAQMGKD09Xbt27dInn3zylx8svPvuuzVp0iSlpqZq7969WrVqleLi4lSnTh3Vq1dP0h/X6Xvvvacvv/xSW7duVa9evQr8BEaS5s6dq3feeUfffvutxowZow0bNhTY99SpUzV//nzt3LlTcXFxOnr0aJH/kY+Pj9e7776rxMREbd++XTt27NCHH36op556StIfv5zl7bff1rZt27R79269//778vX1VfXq1Yu0fVweEhMTNW7cOE2ZMkXffvuttm7dqhkzZmjixImSpO7duyskJEQxMTFau3atdu/erY8//lgpKSnF1kNUVJQiIiLUo0cPffXVV9qwYYN69uypNm3aqFmzZoWuM3z4cL3wwguaM2eOMjIyNHLkSKWnp2vgwIGSpHvvvVd5eXnq16+fduzYoSVLluill16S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\n"
          },
          "metadata": {}
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "product_profit = df.groupby(\"Product Name\")[\"Profit\"].sum()\n",
        "\n",
        "loss_products = product_profit[product_profit < 0]\n",
        "\n",
        "print(\"Number of loss-making products:\", len(loss_products))\n",
        "\n",
        "print(loss_products.sort_values().head(10))\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "Ot2Yj9Vh-4pa",
        "outputId": "c382abf7-a19d-4b18-bde4-e52055534f6e"
      },
      "execution_count": 22,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Number of loss-making products: 301\n",
            "Product Name\n",
            "Cubify CubeX 3D Printer Double Head Print                           -8879.9704\n",
            "Lexmark MX611dhe Monochrome Laser Printer                           -4589.9730\n",
            "Cubify CubeX 3D Printer Triple Head Print                           -3839.9904\n",
            "Chromcraft Bull-Nose Wood Oval Conference Tables & Bases            -2876.1156\n",
            "Bush Advantage Collection Racetrack Conference Table                -1934.3976\n",
            "GBC DocuBind P400 Electric Binding System                           -1878.1662\n",
            "Cisco TelePresence System EX90 Videoconferencing Unit               -1811.0784\n",
            "Martin Yale Chadless Opener Electric Letter Opener                  -1299.1836\n",
            "Balt Solid Wood Round Tables                                        -1201.0581\n",
            "BoxOffice By Design Rectangular and Half-Moon Meeting Room Tables   -1148.4375\n",
            "Name: Profit, dtype: float64\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "segment_sales = df.groupby(\"Segment\")[\"Sales\"].sum()\n",
        "\n",
        "print(segment_sales)\n",
        "\n",
        "plt.figure(figsize=(7,5))\n",
        "segment_sales.plot(kind=\"pie\", autopct=\"%1.1f%%\")\n",
        "\n",
        "plt.title(\"Sales Distribution by Customer Segment\")\n",
        "plt.ylabel(\"\")\n",
        "plt.show()\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 531
        },
        "id": "eA6_nJ-N-6lA",
        "outputId": "b92a111a-4d7d-4b82-a7cc-57aa1c8494c2"
      },
      "execution_count": 21,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Segment\n",
            "Consumer       1.161401e+06\n",
            "Corporate      7.061464e+05\n",
            "Home Office    4.296531e+05\n",
            "Name: Sales, dtype: float64\n"
          ]
        },
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 700x500 with 1 Axes>"
            ],
            "image/png": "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\n"
          },
          "metadata": {}
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "total_customers = df[\"Customer ID\"].nunique()\n",
        "\n",
        "print(\"Total Customers:\", total_customers)\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "X0VIDq0Z-6fo",
        "outputId": "1ed9963f-9ef6-4def-9f8c-424e1afc4388"
      },
      "execution_count": 9,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Total Customers: 793\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "\n",
        "print(\"========== RETAIL SALES ANALYSIS ==========\")\n",
        "\n",
        "print(\"Total Sales:\", round(total_sales, 2))\n",
        "print(\"Total Profit:\", round(total_profit, 2))\n",
        "print(\"Total Orders:\", total_orders)\n",
        "print(\"Total Customers:\", total_customers)\n",
        "\n",
        "print(\"\\nHighest Sales Category:\")\n",
        "print(category_sales.idxmax())\n",
        "\n",
        "print(\"\\nHighest Sales Region:\")\n",
        "print(region_sales.idxmax())\n",
        "\n",
        "print(\"\\nHighest Sales Sub-Category:\")\n",
        "print(subcategory_sales.idxmax())\n",
        "\n",
        "print(\"\\nHighest Sales Customer Segment:\")\n",
        "print(segment_sales.idxmax())\n"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "PjeMY3uA-6dJ",
        "outputId": "59ec9d4e-5c35-49bd-fc16-159370598035"
      },
      "execution_count": 32,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "========== RETAIL SALES ANALYSIS ==========\n",
            "Total Sales: 2297200.86\n",
            "Total Profit: 286397.02\n",
            "Total Orders: 5009\n",
            "Total Customers: 793\n",
            "\n",
            "Highest Sales Category:\n",
            "Technology\n",
            "\n",
            "Highest Sales Region:\n",
            "West\n",
            "\n",
            "Highest Sales Sub-Category:\n",
            "Phones\n",
            "\n",
            "Highest Sales Customer Segment:\n",
            "Consumer\n"
          ]
        }
      ]
    },
    {
      "cell_type": "markdown",
      "source": [
        "# Business Insights – Retail Sales Analysis\n",
        "\n",
        "1. **Overall Sales:** The business generated total sales of 2,297,200.86 and a total profit of 286,397.02.\n",
        "\n",
        "2. **Product Category:** The category with the highest sales can be identified using category-wise sales analysis.\n",
        "\n",
        "3. **Regional Performance:** Regional analysis helps identify the geographical area contributing the highest revenue.\n",
        "\n",
        "4. **Product Performance:** The top 10 products by sales highlight products that contribute significantly to revenue.\n",
        "\n",
        "5. **Monthly Trends:** Monthly sales analysis helps understand changes in sales over time and identify seasonal patterns.\n",
        "\n",
        "6. **Profitability:** Loss-making product analysis helps identify products that may require pricing, discount or cost-management review.\n",
        "\n",
        "7. **Customer Segments:** Customer segment analysis helps understand which customer group contributes most to sales.\n",
        "\n",
        "## Conclusion\n",
        "\n",
        "This project demonstrates the use of Python for retail sales analysis. Pandas was used for data manipulation and aggregation, while Matplotlib and Seaborn were used for data visualisation. The analysis provides insights into sales performance, profitability, customer segments and product categories. These findings can support better business decisions and improve retail performance."
      ],
      "metadata": {
        "id": "ZH4-pBM5d2cr"
      }
    }
  ]
}
The project demonstrates how Python-based data analysis can help understand retail business performance and support data-driven decision-making.[Retail_Sales_Analysis.ipynb](https://github.com/user-attachments/files/36048245/Retail_Sales_Analysis.ipynb)
